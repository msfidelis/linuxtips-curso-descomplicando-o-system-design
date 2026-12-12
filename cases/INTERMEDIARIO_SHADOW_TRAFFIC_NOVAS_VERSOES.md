## Título: Replicação de Tráfego para Validação Segura de Novas Versões

**Nível:** INTERMEDIÁRIO  
**Temas:** Estratégias de deploy, shadow traffic (traffic mirroring), dark launch, comparação de respostas, efeitos colaterais, idempotência, custo de infraestrutura, observabilidade comparativa

## Resumo do Problema

Uma empresa mantém uma API crítica de **cálculo de preços e frete** para um e-commerce. Ela recebe cerca de **4 mil requisições por segundo** e conversa com vários serviços internos e parceiros externos (transportadoras, motores de promoção). Nos últimos meses, três atualizações de versão causaram incidentes: respostas diferentes do esperado, aumento de latência e um vazamento de memória que só apareceu com tráfego real.

Os testes em homologação não reproduzem a variedade de requisições de produção. O time quer passar a **replicar uma parte do tráfego real** da versão atual para a **nova versão**, rodando em um ambiente separado e mais barato, e **comparar** as respostas, a latência, o consumo de recursos e o comportamento com os integradores, **sem afetar os clientes**.

## Requisitos Funcionais
- Espelhar uma porcentagem configurável (ex.: 1%, 10%) do tráfego de produção para a nova versão.
- Ignorar a resposta da nova versão para o cliente: só a versão atual responde.
- **Comparar** as respostas das duas versões e registrar as diferenças (diff), ignorando campos voláteis (timestamps, IDs gerados).
- Comparar métricas de latência, taxa de erro, timeouts e consumo de CPU/memória entre as versões.
- Gerar um relatório por endpoint com a taxa de divergência.
- Desligar a replicação imediatamente se a nova versão ou a infraestrutura compartilhada degradar.

## Requisitos Não Funcionais
- **Zero impacto no cliente**: a replicação não pode aumentar a latência da versão atual em mais de 1 ms (p99).
- **Sem efeitos colaterais**: a versão em teste não pode criar pedidos, cobrar, enviar e-mails ou chamar parceiros externos de forma real.
- **Controle de custo**: o ambiente de teste deve custar uma fração do ambiente de produção e escalar apenas o necessário.
- **Segurança**: dados de produção espelhados devem receber o mesmo nível de proteção de produção.
- **Observabilidade**: painéis comparativos lado a lado das duas versões.

## Restrições
- O ambiente da nova versão tem menos recursos que o de produção.
- Alguns endpoints fazem escrita (POST/PUT) e chamadas a parceiros que cobram por requisição.
- O tráfego espelhado não pode ser enviado para fora da rede da empresa.

## Detalhes e Pistas de Implementação
- Avalie **onde** espelhar: no proxy/service mesh, no API gateway, ou de forma assíncrona copiando requisições para uma fila e reenviando depois.
- O espelhamento deve ser **fire-and-forget**: falhas ou lentidão da nova versão nunca podem bloquear a resposta original.
- Para endpoints com escrita, use **stubs/mocks** dos serviços com efeito colateral, um banco isolado ou um "modo sombra" no código.
- O serviço de **diff** precisa receber as duas respostas para a mesma requisição (correlation ID) e aplicar regras de normalização.
- Use **amostragem** e limite de taxa para não sobrecarregar o ambiente mais barato.
- Depois do shadow, a próxima etapa natural é o **canary release** com rollback automático baseado nas métricas coletadas.

## Extensões / Perguntas de Reflexão (Opcional)
- Como comparar respostas que dependem de dados que mudam a cada segundo (estoque, preço dinâmico)?
- O que fazer quando a divergência é esperada (correção de bug)? Como "aprovar" diferenças?
- Qual a diferença de objetivo entre shadow traffic, canary e blue/green?
- Como usar tráfego gravado (record & replay) para testes de carga?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  C[Clientes] --> GW[Gateway / Proxy com Mirroring]
  GW -- 100% --> V1[Versão Atual - Produção]
  GW -. cópia X% fire-and-forget .-> V2[Nova Versão - Ambiente Sombra]

  V1 --> DEP1[Dependências Reais]
  V2 --> STUB[Stubs de Serviços com Efeito Colateral]
  V2 --> DEP2[Dependências somente leitura]

  V1 -- resposta + correlation id --> CAP[[Fila de Respostas]]
  V2 -- resposta + correlation id --> CAP
  CAP --> DIFF[Serviço de Diff + Normalização]
  DIFF --> REP[(Relatório de Divergências)]

  V1 -.-> OBS[Métricas Comparativas]
  V2 -.-> OBS
  OBS -. degradação .-> GW
```

## Desafio

Escalar a estratégia para:

* 1 API / 4 mil requisições por segundo
* 30 APIs com versões testadas em paralelo
* Plataforma de validação self-service para todos os times da empresa
