## Título: Matching Engine para Corretora de Criptoativos

**Nível:** AVANÇADO  
**Temas:** Event sourcing, ordenação total de eventos, processamento single-threaded determinístico, replicação, snapshots, recuperação de falhas, baixa latência, CQRS, WebSocket, consistência forte

## Resumo do Problema

Uma corretora brasileira de criptoativos opera **120 pares de negociação** (BTC/BRL, ETH/BRL, USDT/BRL, etc.) para cerca de **2 milhões de clientes**. O coração da plataforma é o **matching engine**: o componente que recebe ordens de compra e venda, mantém o **livro de ofertas** (order book) de cada par e executa negócios quando os preços se cruzam.

O motor atual foi construído sobre um banco relacional: cada ordem é uma linha, e o casamento é feito com `SELECT ... FOR UPDATE` nas ordens do lado oposto. Em momentos de alta volatilidade (ex.: notícia que faz o Bitcoin variar 10% em minutos), o sistema sofre com **deadlocks**, latências de vários segundos e, em um incidente recente, **duas ordens foram executadas contra a mesma contraparte**, gerando saldo negativo e prejuízo para a corretora.

O desafio é redesenhar o matching engine para ter **ordenação determinística**, **baixa latência**, **zero inconsistência de saldo** e **recuperação rápida** em caso de falha.

## Requisitos Funcionais
- Receber ordens **limitadas** (preço definido) e **a mercado** (melhor preço disponível), além de **cancelamentos**.
- Casar ordens seguindo prioridade **preço-tempo** (melhor preço primeiro; em empate, a ordem mais antiga).
- Suportar execuções **parciais** (uma ordem grande consumindo várias ordens menores).
- **Bloquear saldo** do cliente no envio da ordem (pré-validação) e liquidar os saldos após cada negócio.
- Publicar em tempo real o **livro de ofertas** (profundidade), os **negócios executados** e o **status das ordens** do cliente.
- Manter histórico completo e **auditável** de todas as ordens e negócios.
- Permitir **suspender** a negociação de um par (circuit breaker de mercado) em caso de variação anormal.

## Requisitos Não Funcionais
- **Latência**: p99 < **5 ms** entre o recebimento da ordem pelo engine e a confirmação do casamento.
- **Throughput**: até **50 mil ordens/segundo** no total, com até 20 mil/s concentradas em um único par (BTC/BRL) em picos.
- **Determinismo**: dado o mesmo log de entrada, o engine deve produzir exatamente o mesmo resultado.
- **Durabilidade**: nenhuma ordem aceita ou negócio executado pode ser perdido.
- **Recuperação**: em caso de falha do nó principal, retomar a operação do par em menos de **10 segundos**.
- **Consistência**: saldo do cliente nunca pode ficar negativo; nenhuma ordem pode ser executada duas vezes.
- **Disseminação**: atualizações do livro entregues a até **200 mil conexões WebSocket** simultâneas.

## Restrições
- Exigências regulatórias impõem retenção de todo o histórico por 5 anos.
- O saldo dos clientes é gerenciado por um serviço de **carteira** separado, que também recebe depósitos e saques.
- Não é permitido usar o banco relacional no caminho crítico do casamento de ordens.

## Detalhes e Pistas de Implementação
- Um padrão comum é o **sequenciador + engine single-threaded por par**: todas as ordens de um par são colocadas em uma sequência total e processadas por uma única thread, eliminando locks.
- O livro de ofertas fica **inteiramente em memória**; a durabilidade vem de um **log de eventos** (event sourcing) gravado antes ou junto do processamento.
- Para recuperação, combine **snapshots** periódicos do livro com o **replay** do log a partir do snapshot.
- Mantenha réplicas **hot standby** que consomem o mesmo log e processam deterministicamente, prontas para assumir.
- Particione o sistema **por par de negociação**: cada par é independente, o que permite escala horizontal (mas pares muito movimentados continuam sendo um gargalo vertical).
- O bloqueio de saldo pode ser feito por um **serviço de risco/pré-trade** antes do sequenciador, evitando que o engine consulte a carteira.
- Separe o lado de escrita (engine) do lado de leitura (livro agregado, histórico, gráficos) usando **CQRS** e projeções alimentadas pelo log.
- Use **fan-out em camadas** para o WebSocket: o engine publica uma vez; gateways de mercado fazem a distribuição e agregação (ex.: snapshots a cada 100 ms).

## Extensões / Perguntas de Reflexão (Opcional)
- Por que um processamento **single-threaded** pode ser mais rápido do que um multi-threaded com locks para este problema?
- Como garantir que o hot standby **não divirja** do primário (ex.: uso de relógio do sistema, números aleatórios, iteração em mapas)?
- O que acontece com as ordens em trânsito durante o failover? Como o cliente sabe se a ordem foi aceita?
- Como integrar o engine com a carteira de forma consistente quando um saque e uma ordem chegam ao mesmo tempo?
- Como oferecer acesso de baixa latência para clientes institucionais (API FIX, colocation) sem comprometer a justiça para clientes de varejo?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  CLI[Clientes - App / API / WebSocket] --> GW[Gateway de Ordens - AuthN, rate limit]

  GW --> RISK[Serviço de Pré-trade / Risco]
  RISK --> WAL[(Carteira - saldos e bloqueios)]

  RISK --> SEQ[Sequenciador por Par]
  SEQ --> LOG[(Log de Eventos Durável - replicado)]

  LOG --> ME1[Matching Engine Primário - single-thread, livro em memória]
  LOG --> ME2[Matching Engine Standby - replay determinístico]

  ME1 -- negócios / status --> OUT[[Stream de Saída]]
  ME1 -. snapshots periódicos .-> SNAP[(Snapshots)]

  OUT --> SETTLE[Liquidação de Saldos]
  SETTLE --> WAL
  OUT --> PROJ[Projeções CQRS - livro agregado, candles, histórico]
  PROJ --> HIST[(Histórico 5 anos)]
  OUT --> MD[Gateways de Market Data]
  MD -- WebSocket --> CLI
```

## Desafio

Escalar o sistema para:

* 120 pares / 50 mil ordens por segundo
* 500 pares / 500 mil ordens por segundo
* Operação global 24x7 com clientes em 3 continentes e requisitos de latência por região
