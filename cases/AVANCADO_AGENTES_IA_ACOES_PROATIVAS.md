## Título: Infraestrutura de Agentes de IA para Ações Proativas

**Nível:** AVANÇADO  
**Temas:** Agentes de IA com tool calling, gatilhos agendados e por evento, estado de conversa, roteamento de mensagens, exatamente uma vez em efeitos externos, human-in-the-loop, guardrails, rate limiting, custo de LLM, auditoria

## Resumo do Problema

Uma distribuidora B2B (fornece insumos para restaurantes) executa manualmente quatro rotinas **proativas**:
- **Cobrança** de pedidos com boleto vencido.
- **Prospecção** de novos clientes a partir de listas de contatos.
- **Pedido de produção** ao fornecedor quando o estoque de um lote fica crítico.
- **Lembrete** para que o restaurante faça o pedido do lote contratado.

As quatro seguem o mesmo padrão: uma **condição no banco** ou uma **agenda** dispara a ação; um contato é feito por **WhatsApp ou e-mail**; pode haver uma **conversa de vários turnos**; e o **resultado** precisa ser registrado.

A proposta é construir uma **infraestrutura compartilhada** (gatilhos, canais, estado de conversa, ferramentas, guardrails e auditoria) em que cada agente é um **plugin** com gatilho, instruções, ferramentas permitidas e política própria. Já existe um **agente de suporte receptivo** no WhatsApp, que deve conviver com os novos agentes **no mesmo número**. O volume estimado é de **40 mil contatos por mês**.

## Requisitos Funcionais
- Motor de **gatilhos** agendados e por evento.
- **Registro de agentes**: instruções, ferramentas permitidas, janela de horário, limite de contatos.
- **Gateway de canais** (WhatsApp e e-mail) com envio e recebimento via webhook.
- **Roteamento** de cada resposta recebida para a conversa e o agente corretos (inclusive o de suporte).
- **Ferramentas de negócio**: segunda via de boleto, rascunho de pedido, ordem de produção.
- **Human-in-the-loop**: passagem para humano e aprovação obrigatória para ações sensíveis (ordem de produção, negociação de dívida).
- **Opt-out** e gestão de consentimento.
- Painel de resultados por agente.

## Requisitos Não Funcionais
- **Exatamente um contato por gatilho**: deduplicação e **revalidação do estado** no momento do envio (não cobrar quem acabou de pagar).
- **Rate limit** por contato e conformidade com as políticas do canal (templates aprovados, janela de 24 h).
- **Latência**: resposta a mensagens recebidas em até ~10 s.
- **Custo**: orçamento de LLM por agente, com alerta e corte.
- **Rastreabilidade**: para cada decisão, registrar instruções, ferramentas chamadas, parâmetros e resultado.
- **Segurança**: agentes só agem por meio de ferramentas com permissão explícita (mitigação de prompt injection).

## Restrições
- LGPD: consentimento, finalidade e opt-out.
- Dados financeiros só podem ser enviados ao contato financeiro autorizado do cliente.
- O sistema de pedidos existente continua sendo a fonte da verdade.
- Um único número de WhatsApp compartilhado por todos os agentes.
- Time pequeno.

## Detalhes e Pistas de Implementação
- Separe as camadas: **gatilhos** → **fila de tarefas de contato** → **runtime de agentes** → **gateway de canais**.
- Gere uma **chave de idempotência** por gatilho (ex.: `cobranca:pedido:123:vencimento:2026-12-01`) e registre-a antes do envio.
- Revalide a condição do gatilho **imediatamente antes** do envio (o boleto ainda está em aberto?).
- O **roteador de conversas** decide qual agente recebe uma mensagem que chega: conversa ativa, intenção detectada ou fallback para o suporte.
- Ferramentas são **APIs internas com escopo**; o agente nunca acessa o banco diretamente. Ações sensíveis criam uma **solicitação de aprovação** em vez de executar.
- Persista o **estado da conversa** (turnos, contexto, agente dono, status) em banco relacional.
- Controle custo com **limites de tokens** por conversa, modelos menores para tarefas simples e cache de respostas a perguntas frequentes.

## Extensões / Perguntas de Reflexão (Opcional)
- Orquestrador central ou agentes autônomos? Qual facilita auditoria e controle?
- Como garantir "exatamente uma vez" em um contato externo quando o envio pode falhar depois de o provedor aceitar a mensagem?
- Como avaliar a qualidade dos agentes em produção (taxa de resolução, escalonamento para humano, reclamações)?
- O que acontece quando o cliente responde à mensagem de cobrança com uma dúvida de suporte?
- Como testar um agente novo sem enviar mensagens reais?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  DB[(Sistema de Pedidos)] --> TRG[Motor de Gatilhos]
  SCH[Agendas] --> TRG
  TRG -- dedup + chave de idempotência --> TQ[[Fila de Contatos]]

  TQ --> RT[Runtime de Agentes]
  REG[(Registro de Agentes - instruções, ferramentas, políticas)] --> RT
  RT <--> LLM[Provedor de LLM]
  RT --> TOOLS[Ferramentas com Escopo - boleto, pedido, produção]
  TOOLS --> DB
  TOOLS -- ação sensível --> HITL[Aprovação Humana]

  RT --> CONV[(Estado das Conversas)]
  RT --> CGW[Gateway de Canais - rate limit, templates]
  CGW --> WA[WhatsApp]
  CGW --> EM[E-mail]
  WA -- webhook --> ROUT[Roteador de Conversas]
  EM -- webhook --> ROUT
  ROUT --> RT
  ROUT --> SUP[Agente de Suporte Existente]

  RT --> AUD[(Auditoria de Decisões e Custos)]
```

## Desafio

Escalar o sistema para:

* 4 agentes / 40 mil contatos por mês
* 20 agentes / 1 milhão de contatos por mês
* Plataforma oferecida para outras empresas criarem seus próprios agentes (multi-tenant)
