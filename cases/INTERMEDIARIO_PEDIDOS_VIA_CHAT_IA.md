## Título: Pedidos via Chat com Agente de IA e Pagamento Assíncrono em Plataforma de Food Service

**Nível:** INTERMEDIÁRIO  
**Temas:** Máquina de estados, confirmação assíncrona via webhook, idempotência, freshness de dados e invalidação de cache, WebSocket, multi-tenancy, integração com agentes de IA

## Resumo do Problema

Uma plataforma SaaS de gestão para restaurantes atende **300 estabelecimentos** (tenants). Ela quer lançar um novo canal de vendas: um **agente de IA** conversa com o consumidor pelo chat, monta o pedido e, no final, gera um **link de pagamento**. A confirmação do pagamento chega de forma **exclusivamente assíncrona**, via webhook do gateway de pagamento.

Os componentes são:
- **Agente de IA externo**: usa a API da plataforma como única fonte de verdade para consultar cardápio, preços e disponibilidade, e para criar pedidos.
- **API REST**: controla o estado do pedido (rascunho → aguardando pagamento → confirmado → em preparo) e recebe os webhooks do gateway.
- **Servidor WebSocket** (já existente): envia eventos em tempo real para o painel do restaurante.
- **Gateway de pagamento**: confirma a transação por webhook, às vezes com atraso, às vezes mais de uma vez.

Os problemas: o agente toma decisões com **dados desatualizados** (item que acabou, preço que mudou), webhooks duplicados ou fora de ordem geram estados inconsistentes, e o painel do restaurante às vezes não mostra pedidos já pagos.

## Requisitos Funcionais
- Autenticar o agente com token de escopo restrito a um tenant.
- Consultar cardápio, preços e disponibilidade em tempo real.
- Criar o pedido em estado **rascunho**, validando disponibilidade e preço no momento da criação.
- Gerar o link de pagamento e mover o pedido para **aguardando pagamento**.
- Receber o webhook do gateway e mover o pedido para **confirmado** ou **falhou**.
- Notificar o painel do restaurante e o agente (para avisar o consumidor) a cada mudança de estado.
- Expirar pedidos não pagos após 15 minutos e liberar itens reservados.

## Requisitos Não Funcionais
- **Latência**: média < 200 ms nos endpoints usados pelo agente.
- **Tempo real**: eventos no painel em até 3 segundos após a mudança de estado.
- **Idempotência**: retentativas do agente e webhooks duplicados não podem criar pedidos ou cobranças em duplicidade.
- **Isolamento**: um tenant nunca acessa dados de outro.
- **Escala**: até 500 sessões de chat simultâneas por tenant; volume de pedidos 50% maior que o atual.
- **Disponibilidade**: SLO ≥ 99,5%.

## Restrições
- A confirmação do pagamento é apenas por webhook; não há resposta síncrona de sucesso.
- O agente não tem acesso direto ao banco de dados.
- O sistema de WebSockets já existe e deve ser reaproveitado.
- O MVP só suporta pagamento online.

## Detalhes e Pistas de Implementação
- Modele o pedido como uma **máquina de estados** com transições válidas explícitas; transições inválidas (ex.: webhook de pagamento para um pedido expirado) devem ir para tratamento especial (estorno automático).
- Exija **chave de idempotência** na criação de pedidos e use o **ID do evento** do gateway para deduplicar webhooks.
- Valide preço e disponibilidade **no servidor** ao criar o pedido; nunca confie no valor enviado pelo agente.
- Para o cache do cardápio, use **TTL curto** combinado com **invalidação por evento** quando o restaurante alterar algo.
- Publique mudanças de estado via **outbox** para que o WebSocket e o agente recebam eventos consistentes com o banco.
- Tenha um job de **reconciliação** que consulta o gateway para pedidos parados em "aguardando pagamento".

## Extensões / Perguntas de Reflexão (Opcional)
- O que fazer se o webhook de pagamento chegar depois que o pedido expirou e o item esgotou?
- Como evitar que um agente de IA mal configurado crie centenas de pedidos rascunho?
- Como lidar com pedidos de um restaurante que está com o painel offline?
- Que ferramentas (tools) a API deve expor ao agente, e quais nunca devem ser expostas?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  CONS[Consumidor] <--> AG[Agente de IA Externo]
  AG -- token por tenant --> API[API de Pedidos]

  API --> CAT[Serviço de Cardápio]
  CAT --> CC[(Cache de Cardápio - TTL + invalidação)]
  CAT --> DB[(Banco - pedidos e cardápio por tenant)]
  API --> DB

  API -- cria link --> PG[Gateway de Pagamento]
  PG -- webhook --> API

  DB -- outbox --> BUS[[Eventos de Pedido]]
  BUS --> WS[Servidor WebSocket]
  WS --> PAINEL[Painel do Restaurante]
  BUS --> AG

  REC[Job de Reconciliação / Expiração] --> DB
  REC --> PG
```

## Desafio

Escalar o sistema para:

* 300 restaurantes / 36 mil pedidos por dia
* 3.000 restaurantes / 500 mil pedidos por dia
* 30.000 restaurantes em vários países, com múltiplos gateways de pagamento
