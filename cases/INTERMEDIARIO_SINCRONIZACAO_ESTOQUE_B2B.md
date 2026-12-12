## Título: Sincronização de Estoque entre Marketplace B2B e ERPs de Fornecedores

**Nível:** INTERMEDIÁRIO  
**Temas:** Conectores plugáveis (adapter), pull vs. push, sincronização completa e incremental, reconciliação, outbox, idempotência, isolamento de falhas, rate limiting, consistência eventual entre fontes da verdade

## Resumo do Problema

Um marketplace B2B conecta **restaurantes** a **fornecedores de embalagens**. Os pedidos são feitos no marketplace, mas o **saldo físico** de cada produto fica no ERP de cada fornecedor. Hoje a sincronização é manual: o fornecedor envia uma planilha com o estoque e alguém importa os dados periodicamente. A defasagem de dias gera **venda sem saldo**, cancelamentos e rupturas não detectadas.

São cerca de **30 fornecedores** e **1.000 SKUs** ativos, com expectativa de crescer 10x em dois anos. Os ERPs são heterogêneos: alguns têm API REST moderna, outros só exportam arquivos, e um ou outro aceita webhooks. Além de ler o estoque, o marketplace precisa **enviar o pedido** ao ERP e **confirmar a baixa**.

## Requisitos Funcionais
- Cadastro de **conector** por fornecedor: tipo (API pull, push/webhook ou arquivo), credenciais e frequência.
- Mapeamento entre o código do produto no fornecedor e o SKU interno, com **fila de pendências** para itens não mapeados.
- **Sincronização completa** periódica e **incremental** quando o ERP suportar.
- Envio do pedido ao ERP e confirmação da baixa de estoque.
- **Reconciliação** com relatório de divergências entre marketplace e ERP.
- Alertas de conector com falha, dado desatualizado e estoque crítico.
- Histórico de cada snapshot de estoque recebido.
- Upload de planilha como **fallback**, entrando no mesmo pipeline.

## Requisitos Não Funcionais
- **Defasagem**: no máximo 15 minutos para fornecedores com API.
- **Idempotência**: o mesmo pedido ou evento nunca gera baixa duplicada.
- **Isolamento de falhas**: um ERP fora do ar não afeta os demais.
- **Respeito a limites**: rate limit configurável por ERP.
- **Consistência eventual explícita**: o ERP é a fonte da verdade do **saldo físico**; o marketplace é a fonte da verdade das **reservas** de pedidos em andamento.
- **Observabilidade**: latência, taxa de erro e idade do último sync por conector.

## Restrições
- Não há controle sobre os ERPs (API, disponibilidade e limites variam).
- O esquema de pedidos existente deve ser mantido.
- Credenciais dos fornecedores ficam criptografadas e nunca expostas.
- Time pequeno e custo de infraestrutura baixo.

## Detalhes e Pistas de Implementação
- Defina uma **interface de conector** (buscar estoque, enviar pedido, confirmar baixa) e implemente um adapter por tipo de integração, evitando "um `if` por fornecedor".
- Todos os conectores produzem o mesmo **evento normalizado** (snapshot ou delta de estoque), consumido por um único pipeline.
- O **saldo disponível para venda** = saldo do ERP − reservas abertas no marketplace. Defina **margem de segurança** para produtos com dado antigo.
- Use **outbox** para enviar pedidos ao ERP com retentativa e chave de idempotência.
- Execute cada conector em **fila/worker isolado**, com circuit breaker e backoff próprios.
- Marque produtos com sincronização muito antiga como **indisponíveis** ou "sob consulta".

## Extensões / Perguntas de Reflexão (Opcional)
- Pull vs. push quando o fornecedor não tem webhook: qual intervalo de polling equilibra frescor e custo?
- Como resolver o conflito entre uma reserva no marketplace e um saldo do ERP que mudou por uma venda em outro canal?
- Como permitir que o próprio fornecedor configure seu conector sem envolver o time de engenharia?
- O que muda se o marketplace passar a ter 1.000 fornecedores?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Fornecedores
    E1[ERP com API REST]
    E2[ERP com Webhook]
    E3[ERP com Arquivo / Planilha]
  end

  SCH[Agendador] --> C1[Conector Pull]
  C1 --> E1
  E2 --> C2[Conector Push]
  E3 --> C3[Conector Arquivo]

  C1 --> NORM[[Eventos de Estoque Normalizados]]
  C2 --> NORM
  C3 --> NORM

  NORM --> MAP[Mapeamento SKU + Pendências]
  MAP --> STK[(Estoque e Snapshots)]
  STK --> MKT[Marketplace - saldo disponível = ERP - reservas]

  MKT --> PED[(Pedidos + Outbox)]
  PED --> SEND[Envio de Pedidos - idempotente]
  SEND --> E1
  SEND --> E2

  REC[Reconciliação] --> STK
  REC --> ALR[Alertas]
```

## Desafio

Escalar o sistema para:

* 30 fornecedores / 1.000 SKUs
* 300 fornecedores / 50 mil SKUs
* 3.000 fornecedores com autoatendimento para cadastro de conectores
