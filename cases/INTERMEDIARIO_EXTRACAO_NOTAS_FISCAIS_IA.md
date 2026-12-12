## Título: Extração e Classificação de Dados de Notas Fiscais com IA

**Nível:** INTERMEDIÁRIO  
**Temas:** Pipelines assíncronos, orquestração de etapas, máquina de estados, reprocessamento a partir da etapa com falha, deduplicação por hash, cache de resultados, object storage, integração com IA

## Resumo do Problema

Uma empresa oferece um serviço de **digitalização de notas fiscais** para escritórios de contabilidade e empresas de gestão de despesas. Os clientes enviam imagens de notas em formatos variados: papel escaneado, fotos tiradas com o celular ou PDFs convertidos em imagem. O sistema precisa:

1. Otimizar a imagem (corrigir rotação, contraste, recorte).
2. Extrair o texto com **OCR**.
3. **Classificar** a nota por categoria usando IA (supermercado, farmácia, combustível, papelaria etc.).
4. Extrair os **campos estruturados** de acordo com a categoria (itens, quantidades, valores, CNPJ, data).
5. **Validar** os dados (ex.: CNPJ existente, soma dos itens igual ao total).
6. Persistir os dados vinculados à imagem original e à otimizada.

Hoje tudo roda em uma única máquina virtual. Quando uma etapa falha, um `cron` verifica no banco quais notas pararam e reinicia o processamento. Com a chegada de novos clientes, o volume vai crescer de **20 mil** para **1 milhão de notas por dia**. Além disso, foi identificado que cerca de **15% das imagens são duplicadas** (a mesma nota enviada mais de uma vez), e cada execução dos modelos de IA tem custo relevante.

## Requisitos Funcionais
- Receber imagens de notas via API, individualmente ou em lote.
- Executar as etapas de otimização, OCR, classificação, extração e validação.
- Identificar **imagens duplicadas** e reaproveitar o resultado já processado.
- Permitir **reprocessar** uma nota a partir da etapa que falhou, sem repetir as anteriores.
- Expor o **status** de cada nota e de cada lote.
- Encaminhar para **revisão humana** notas com baixa confiança da IA ou falha de validação.
- Manter referência entre imagem original, imagem otimizada e dados extraídos (auditoria).

## Requisitos Não Funcionais
- **Escalabilidade**: até 1 milhão de notas/dia, com picos de 10x no fechamento contábil do mês.
- **Tempo de processamento**: p95 < 2 minutos por nota fora de picos.
- **Custo**: nenhuma imagem idêntica deve passar duas vezes pelos modelos de IA.
- **Resiliência**: falha de uma etapa ou de um provedor externo não perde a nota nem bloqueia as demais.
- **Disponibilidade**: recebimento de notas 24/7 com 99,9%.
- **Segurança**: upload autenticado, dados de clientes isolados, imagens criptografadas em repouso.
- **Observabilidade**: tempo e taxa de erro por etapa, notas paradas, custo de IA por cliente.

## Restrições
- O OCR e a classificação usam serviços de IA com limite de requisições por minuto.
- A validação de CNPJ depende de uma fonte externa lenta.
- Os dados extraídos precisam ser guardados por pelo menos 5 anos.

## Detalhes e Pistas de Implementação
- Modele o processamento como uma **máquina de estados** por nota (recebida → otimizada → texto extraído → classificada → extraída → validada → concluída / revisão / erro).
- Compare **coreografia** (cada etapa publica um evento para a próxima) e **orquestração** (um orquestrador de workflows controla as etapas). Qual facilita o reprocessamento a partir de uma etapa?
- Salve o resultado de cada etapa (em object storage ou banco) para que a retomada não repita trabalho.
- Calcule um **hash do conteúdo** da imagem no recebimento. Para fotos diferentes da mesma nota, avalie um hash perceptual ou a chave da nota fiscal.
- Use **filas separadas por etapa** com escalas independentes, e controle a vazão para respeitar o limite dos provedores de IA.
- Cacheie consultas de CNPJ com TTL longo.
- Substitua o `cron` de recuperação por **timeouts por etapa** e **DLQ**, mantendo um job de varredura apenas como rede de segurança.

## Extensões / Perguntas de Reflexão (Opcional)
- Se o modelo de classificação mudar de versão, as notas antigas devem ser reprocessadas? Como fazer isso sem parar o fluxo normal?
- O reaproveitamento por hash pode vazar dados de um cliente para outro? Como isolar?
- Como priorizar clientes com SLA maior durante o fechamento do mês?
- Como medir a **qualidade** da extração ao longo do tempo?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  C[Clientes / API] --> UP[API de Upload]
  UP --> RAW[(Object Storage - originais)]
  UP --> DEDUP{Hash já processado?}
  DEDUP -- sim --> RES[(Resultados)]
  DEDUP -- não --> ORQ[Orquestrador / Máquina de Estados]

  ORQ --> Q1[[Otimização]] --> W1[Workers de Imagem]
  ORQ --> Q2[[OCR]] --> W2[Workers OCR] --> AI1[Serviço de OCR]
  ORQ --> Q3[[Classificação e Extração]] --> W3[Workers IA] --> AI2[Modelo de Classificação]
  ORQ --> Q4[[Validação]] --> W4[Workers de Validação] --> CNPJ[Consulta CNPJ + Cache]

  W1 --> OPT[(Object Storage - otimizadas)]
  W4 --> RES
  ORQ --> ST[(Estado por Nota e Etapa)]
  ORQ -- baixa confiança --> REV[Fila de Revisão Humana]
  ORQ -- falha persistente --> DLQ[[DLQ]]
```

## Desafio

Escalar o sistema para:

* 20 mil notas/dia
* 1 milhão de notas/dia
* 10 milhões de notas/dia com clientes em vários países e layouts de documentos diferentes
