## Título: Agendador Distribuído de Jobs para Cobranças Recorrentes

**Nível:** INTERMEDIÁRIO  
**Temas:** Concorrência, locks distribuídos, eleição de líder, idempotência, filas de prioridade, particionamento, tolerância a falhas, single point of failure

## Resumo do Problema

Uma empresa de assinaturas (streaming de música, clube de livros e software SaaS) cobra cerca de **4 milhões de assinantes por mês**. Cada assinatura tem um dia de vencimento, e diversas tarefas precisam ser executadas em horários específicos: gerar a cobrança, tentar o pagamento, enviar lembretes, retentar cobranças recusadas e suspender assinaturas inadimplentes.

Hoje tudo isso roda em uma **única máquina** com `cron`, que executa um script às 00h. O script lê todas as assinaturas que vencem no dia e processa uma por uma. Os problemas:

- Quando a máquina reiniciou durante a execução, **milhares de clientes não foram cobrados** e ninguém percebeu por 3 dias.
- Ao tentar adicionar uma segunda máquina para "ter redundância", vários clientes foram **cobrados em duplicidade**.
- No dia 1º e no dia 10 (vencimentos mais populares), o processamento leva mais de 14 horas.

O desafio é projetar um **agendador distribuído** que execute milhões de jobs no horário certo, sem duplicidade, sem perda e com escala horizontal.

## Requisitos Funcionais
- Agendar jobs **únicos** (executar em uma data/hora) e **recorrentes** (expressão cron ou regra "todo dia X do mês").
- Executar cada job **no máximo uma vez com efeito** (sem cobranças duplicadas), mesmo com falhas e retries.
- Permitir **cancelar** ou **reagendar** jobs pendentes (ex.: cliente cancelou a assinatura).
- Política de **retry** configurável por tipo de job (ex.: retentar cobrança recusada em 1, 3 e 7 dias).
- Consultar o **status** de qualquer job (agendado, em execução, sucesso, falha, cancelado) e o histórico de execuções.
- Suportar **prioridades**: cobranças são mais importantes que lembretes por e-mail.

## Requisitos Não Funcionais
- **Precisão**: jobs devem iniciar em até **60 segundos** após o horário agendado (p99), fora de dias de pico.
- **Throughput**: processar os 600 mil vencimentos do dia 10 em até **2 horas**.
- **Disponibilidade**: nenhum componente único pode parar o agendamento (sem SPOF).
- **Durabilidade**: um job agendado e confirmado nunca é perdido.
- **Escalabilidade**: adicionar workers deve aumentar a vazão de forma aproximadamente linear.
- **Observabilidade**: jobs atrasados, taxa de falha por tipo, tempo de fila e alertas para jobs "presos" em execução.

## Restrições
- O gateway de pagamentos externo aceita no máximo **500 requisições por segundo** e suporta **chave de idempotência**.
- Os jobs chamam serviços que podem demorar até 30 segundos para responder.

## Detalhes e Pistas de Implementação
- Separe o **agendador** (descobre quais jobs estão vencidos) dos **executores** (processam os jobs) usando uma fila.
- Para evitar duplicidade na descoberta, avalie: **eleição de líder**, **particionamento** dos jobs por hash entre instâncias ou `SELECT ... FOR UPDATE SKIP LOCKED`.
- Use **lease** com expiração (visibility timeout) para que jobs travados em um worker que morreu voltem para a fila.
- Garanta idempotência ponta a ponta usando o ID do job (ou `assinaturaId + competência`) como **chave de idempotência** no gateway de pagamento.
- Indexe jobs por `next_run_at` e status; avalie particionar a tabela por data.
- Aplique **rate limiting** global nos executores de cobrança para respeitar o limite do gateway.
- Para distribuir o pico, considere espalhar os horários de execução ao longo do dia de vencimento (jitter).

## Extensões / Perguntas de Reflexão (Opcional)
- Qual a diferença prática entre "exactly-once" e "at-least-once com idempotência"? É possível ter exactly-once de verdade aqui?
- O que acontece se o relógio de dois nós estiver dessincronizado em alguns segundos?
- Como reprocessar com segurança todos os jobs de um dia em que o gateway ficou fora do ar?
- Faz sentido usar uma ferramenta pronta (ex.: motor de workflows) em vez de construir? Quais critérios usar?
- Como lidar com assinaturas em **fusos horários** diferentes?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  API[API de Agendamento] --> JDB[(Banco de Jobs - next_run_at, status, lease)]

  subgraph Agendadores
    S1[Scheduler - partição 1]
    S2[Scheduler - partição 2]
    S3[Scheduler - partição N]
  end

  JDB --> S1
  JDB --> S2
  JDB --> S3

  S1 --> QA[[Fila Alta Prioridade - Cobranças]]
  S2 --> QA
  S3 --> QB[[Fila Baixa Prioridade - Lembretes]]

  QA --> EX1[Executores de Cobrança]
  QB --> EX2[Executores de Notificação]

  EX1 -- rate limit 500 rps + idempotency key --> GW[Gateway de Pagamento Externo]
  EX2 --> NOT[Serviço de Notificações]

  EX1 -- status / retry --> JDB
  EX2 -- status / retry --> JDB
  EX1 -- falha permanente --> DLQ[[DLQ]]

  MON[Monitor de Jobs Atrasados / Presos] --> JDB
```

## Desafio

Escalar o sistema para:

* 4 milhões de assinaturas
* 40 milhões de assinaturas
* 400 milhões de jobs/mês, incluindo jobs de outros produtos da empresa (plataforma compartilhada)
