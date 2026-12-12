## Título: Plataforma de Entrega de Webhooks para Gateway de Pagamentos

**Nível:** INTERMEDIÁRIO  
**Temas:** Mensageria, retries com backoff, idempotência, bulkhead, isolamento de tenants, noisy neighbor, assinatura de mensagens, DLQ, observabilidade

## Resumo do Problema

Um gateway de pagamentos atende cerca de **20 mil lojistas**. Sempre que algo acontece com um pagamento (aprovado, recusado, estornado, chargeback), o lojista é avisado por um **webhook**: uma chamada HTTP para uma URL configurada por ele.

Hoje o envio é feito por um único pool de workers que consome uma fila compartilhada. Na última Black Friday, um lojista grande teve o servidor fora do ar por 3 horas. Os workers ficaram presos em timeouts tentando entregar os eventos dele, a fila acumulou mais de 4 milhões de mensagens e **todos os outros lojistas** passaram a receber webhooks com mais de uma hora de atraso. Vários pedidos foram cancelados porque os lojistas não souberam que o pagamento havia sido aprovado.

O desafio é redesenhar a plataforma para garantir **entrega confiável**, **isolamento entre lojistas** e **visibilidade** sobre o que foi ou não entregue.

## Requisitos Funcionais
- Lojistas cadastram uma ou mais URLs de destino e escolhem quais **tipos de evento** desejam receber.
- Cada evento deve ser entregue **pelo menos uma vez** (at-least-once) a cada URL inscrita.
- Retentativas automáticas com **backoff exponencial** por até **72 horas**.
- Cada mensagem deve conter um **ID único** e uma **assinatura HMAC** para que o lojista valide a origem.
- Painel para o lojista consultar entregas, status HTTP recebido, tempo de resposta e **reenviar** eventos manualmente.
- Desativar automaticamente endpoints que falham continuamente por mais de 72h, notificando o lojista por e-mail.

## Requisitos Não Funcionais
- **Latência**: p95 < 5 segundos entre a ocorrência do evento e a primeira tentativa de entrega.
- **Volume**: 30 milhões de eventos/dia, com picos de **3.000 eventos/segundo** em datas promocionais.
- **Isolamento**: a lentidão ou falha de um lojista **não pode** afetar a latência de entrega dos demais.
- **Durabilidade**: nenhum evento pode ser perdido, mesmo com falhas dos workers.
- **Disponibilidade**: 99,95% mensal.
- **Segurança**: proteção contra **SSRF** (URLs apontando para a rede interna), TLS obrigatório, rotação de segredos HMAC.
- **Retenção**: histórico de entregas por 30 dias.

## Restrições
- O serviço de pagamentos publica eventos em um tópico de mensageria já existente e não pode ser alterado.
- O lojista pode responder lentamente (até 30s) ou nunca responder; o timeout por chamada deve ser limitado.

## Detalhes e Pistas de Implementação
- Aplique o **bulkhead pattern**: separe recursos (filas, workers ou limites de concorrência) por lojista ou por **faixa de saúde** do endpoint.
- Avalie uma fila de **retentativa separada** da fila de primeira tentativa, para que retries não disputem com eventos novos.
- Use **circuit breaker por endpoint**: após N falhas seguidas, pare de tentar por um período e acumule os eventos.
- Controle **concorrência máxima por lojista** para não derrubar servidores pequenos (seja um bom cidadão).
- Persista o estado de cada entrega (pendente, entregue, falhou, desistiu) para alimentar o painel e o reenvio.
- Envie o **ID do evento** em um header para que o lojista faça deduplicação do lado dele.
- Bloqueie IPs privados, `localhost` e endereços de metadados de nuvem resolvidos a partir da URL cadastrada.

## Extensões / Perguntas de Reflexão (Opcional)
- É necessário garantir **ordem** de entrega por pagamento (ex.: "aprovado" antes de "estornado")? Qual o custo disso?
- Uma fila por lojista escala para 20 mil lojistas? E para 500 mil?
- Como priorizar eventos críticos (pagamento aprovado) sobre eventos informativos?
- Como medir e expor um **SLO de entrega** por lojista?
- Seria útil oferecer uma API de **pull** (o lojista busca eventos pendentes) como alternativa ao push?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  PAY[Serviço de Pagamentos] --> TOP[[Tópico de Eventos de Pagamento]]

  TOP --> RT[Roteador de Assinaturas]
  RT --> SUBS[(Assinaturas e Endpoints)]

  RT --> QH[[Fila - Endpoints Saudáveis]]
  RT --> QD[[Fila - Endpoints Degradados]]

  QH --> WH[Pool de Workers A]
  QD --> WD[Pool de Workers B - concorrência limitada]

  WH --> CB{Circuit Breaker por Endpoint}
  WD --> CB
  CB --> M[Servidores dos Lojistas]

  WH -- falha --> RQ[[Fila de Retry com Backoff]]
  WD -- falha --> RQ
  RQ --> QD
  RQ -- após 72h --> DLQ[[DLQ / Desistência]]

  WH --> DS[(Histórico de Entregas)]
  WD --> DS
  PANEL[Painel do Lojista] --> DS
  PANEL -- reenvio manual --> QH
```

## Desafio

Escalar o sistema para:

* 20 mil lojistas / 30 milhões de eventos por dia
* 200 mil lojistas / 300 milhões de eventos por dia
* 2 milhões de lojistas / 3 bilhões de eventos por dia
