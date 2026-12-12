## Título: Home Broker — Gestão de Ordens, Saldo e Custódia

**Nível:** AVANÇADO  
**Temas:** Consistência forte, ledger financeiro, reserva de saldo, máquina de estados de ordens, idempotência, integração com bolsa/exchange, reconciliação, event sourcing, CQRS, tempo real

## Resumo do Problema

Uma corretora de investimentos oferece um **home broker** web e mobile para **1,5 milhão de clientes** negociarem ações, fundos imobiliários e ETFs. Diferente da bolsa, a corretora **não faz o casamento** das ordens: ela recebe a ordem do cliente, valida, **reserva o saldo**, envia para a bolsa, recebe as execuções (totais ou parciais) e atualiza **saldo, posição e custódia** do cliente.

O sistema atual tem problemas sérios em dias de alta volatilidade:
- Clientes conseguiram enviar duas ordens que, juntas, ultrapassavam o saldo disponível (**saldo negativo**).
- Execuções parciais recebidas fora de ordem deixaram a **posição** do cliente incorreta por horas.
- Ao reenviar uma ordem após timeout, a corretora gerou **ordens duplicadas** na bolsa.
- A conciliação com a câmara de liquidação no fim do dia encontrou diferenças que levaram dias para ser explicadas.

Em uma variação do problema, a mesma arquitetura deve servir para uma **corretora de criptoativos** que liquida operações em blockchain.

## Requisitos Funcionais
- Enviar ordens de compra e venda (a mercado, limitada, stop), alterar e cancelar.
- **Pré-validação de risco**: saldo, limite, posição disponível para venda, restrições do ativo.
- Reservar saldo (compra) ou quantidade de ativos (venda) no envio da ordem.
- Enviar ordens à bolsa e receber confirmações, execuções parciais/totais, rejeições e cancelamentos.
- Atualizar **saldo**, **posição** e **preço médio** após cada execução.
- Exibir status das ordens, livro de ofertas e cotações em tempo quase real.
- Manter trilha de auditoria imutável de todas as movimentações.
- **Reconciliar** diariamente com a câmara de liquidação e o custodiante.

## Requisitos Não Funcionais
- **Consistência forte** para saldo, reservas e posição: nunca negativos, nunca duplicados.
- **Latência**: p99 < 50 ms entre receber a ordem e enviá-la à bolsa (dentro da corretora).
- **Volume**: 500 mil ordens/dia em média; picos de 3 mil ordens/segundo na abertura do pregão.
- **Disponibilidade**: 99,99% durante o pregão.
- **Rastreabilidade**: qualquer valor de saldo deve ser explicável a partir das movimentações.
- **Segurança**: autenticação forte, assinatura de ordens, proteção contra manipulação.
- **Tempo real**: status de ordens e cotações entregues em < 1 s.

## Restrições
- Requisitos regulatórios de auditoria e retenção por vários anos.
- A comunicação com a bolsa segue protocolo e sessões definidas por ela (sequência de mensagens, reconexão).
- Nem todos os componentes podem priorizar disponibilidade acima de consistência.

## Detalhes e Pistas de Implementação
- Modele saldo e posição como um **ledger de partidas dobradas**: o saldo é derivado das movimentações (reserva, liberação, débito, crédito), nunca sobrescrito.
- Garanta a reserva com **serialização por conta** (fila particionada por cliente ou lock por conta) ou com operações atômicas condicionais.
- A ordem é uma **máquina de estados** (nova → validada → enviada → parcialmente executada → executada / cancelada / rejeitada) e cada mensagem da bolsa tem **ID único** para idempotência.
- Gere um **ID de ordem do cliente** antes de enviar à bolsa: em caso de timeout, consulte o status em vez de reenviar.
- Separe o lado de escrita (ordens + ledger) do lado de leitura (extrato, posição consolidada, gráficos) com **CQRS**.
- Use **event sourcing** ou outbox para publicar mudanças a quem precisa (notificações, cotações, back-office).
- Cotações e livro de ofertas vêm de um **feed de mercado** separado, distribuído em fan-out por WebSocket.

## Extensões / Perguntas de Reflexão (Opcional)
- Onde está o limite de consistência forte? Precisa valer para todo o sistema ou só para a conta do cliente?
- Como lidar com uma execução que chega da bolsa depois que o cliente "cancelou" a ordem?
- Como seria a liquidação em blockchain, com confirmação probabilística e taxas variáveis?
- Como reconciliar quando a corretora, o custodiante e a câmara apresentam três números diferentes?
- Como testar a abertura do pregão com 3 mil ordens/segundo de forma realista?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  CLI[Web / Mobile] --> GW[API Gateway - AuthN, assinatura]
  GW --> OMS[Gestão de Ordens - máquina de estados]
  OMS --> RISK[Pré-trade / Risco]
  RISK --> LED[(Ledger - saldo, reservas, posição)]
  OMS --> ODB[(Ordens)]
  OMS --> FIX[Gateway de Sessão com a Bolsa]
  FIX <--> EXC[Bolsa / Exchange]
  FIX -- execuções --> OMS
  OMS --> LED

  ODB -- outbox --> BUS[[Eventos]]
  LED -- outbox --> BUS
  BUS --> READ[Projeções - extrato, posição, preço médio]
  BUS --> NOT[Notificações / WebSocket]
  MD[Feed de Mercado] --> FAN[Fan-out de Cotações] --> CLI

  REC[Reconciliação Diária] --> LED
  REC --> CUST[Custodiante / Câmara de Liquidação]
```

## Desafio

Escalar o sistema para:

* 1,5 milhão de clientes / 3 mil ordens por segundo no pico
* 10 milhões de clientes / 30 mil ordens por segundo
* Corretora multiativo (ações, cripto, renda fixa) em vários países
