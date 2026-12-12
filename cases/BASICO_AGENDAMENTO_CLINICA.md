# Agendamento Online para Rede de Clínicas

**Nível:** básico  
**Tema(s):** modelagem relacional, concorrência, transações ACID, locks, índices, notificações assíncronas  
**Resumo do problema:**  
Uma rede com **12 clínicas** e cerca de **150 profissionais de saúde** (médicos, dentistas, fisioterapeutas) quer substituir o agendamento por telefone por um sistema online. Pacientes escolhem especialidade, unidade, profissional e horário. Na primeira semana de testes de um protótipo simples, ocorreram vários casos de **dois pacientes agendados no mesmo horário** com o mesmo profissional, gerando reclamações e atrasos.

O desafio é projetar um sistema de agendamento simples, barato e **correto**: nunca permitir conflito de horários, mesmo quando vários pacientes tentam o mesmo horário ao mesmo tempo.

## Requisitos Funcionais
- Cadastro de **agendas** dos profissionais: dias da semana, horários de atendimento, duração da consulta e bloqueios (férias, feriados).
- Consulta de **horários disponíveis** por especialidade, unidade, profissional e data.
- **Agendar**, **remarcar** e **cancelar** consultas (cancelamento até 24h antes).
- Enviar **confirmação** por e-mail/SMS no agendamento e **lembrete** 24h antes.
- Painel da recepção com a agenda do dia de cada unidade.
- Lista de espera opcional: avisar pacientes quando um horário for liberado.

## Requisitos Não Funcionais
- **Consistência forte**: zero agendamentos duplicados para o mesmo profissional e horário.
- **Latência**: consulta de disponibilidade p95 < 300 ms; confirmação de agendamento p95 < 500 ms.
- **Disponibilidade**: 99,5% mensal (horário comercial é o mais crítico).
- **Volume**: cerca de **3 mil agendamentos/dia**, com pico às segundas-feiras às 8h.
- **Privacidade**: dados de saúde e contato protegidos conforme LGPD; logs sem dados pessoais.
- **Custo**: infraestrutura enxuta, preferencialmente um único banco relacional gerenciado.

## Restrições
- Envio de SMS e e-mail é feito por provedor externo que pode ficar lento ou indisponível.
- A recepção também agenda pelo telefone usando o mesmo sistema; não existem dois "canais" separados.

## Detalhes e Pistas de Implementação
- Modele os horários como **slots** materializados (uma linha por profissional + data/hora) ou calcule a disponibilidade a partir das regras da agenda. Qual é mais simples para evitar conflitos?
- Uma **constraint de unicidade** (`professional_id`, `start_at`) no banco já resolve boa parte do problema. Por quê?
- Compare **lock pessimista** (`SELECT ... FOR UPDATE`), **lock otimista** (coluna de versão) e **unique constraint**.
- O envio de confirmação **não deve** fazer parte da transação do agendamento: use uma fila ou o padrão **outbox**.
- Considere uma **pré-reserva com expiração** (ex.: 5 minutos) enquanto o paciente preenche os dados.
- Crie índices pensando nas consultas mais comuns (disponibilidade por profissional e data).

## Extensões / Perguntas de Reflexão (Opcional)
- Como tratar consultas de **durações diferentes** (30, 45 e 60 minutos) sem sobreposição?
- E se a rede crescer para **500 clínicas**? O banco único continua suficiente?
- Como lidar com **fuso horário** se a rede abrir unidades em outros estados?
- Como evitar que um bot reserve todos os horários de um profissional muito procurado?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Client
    P[Paciente - Web/App]
    R[Recepção]
  end

  subgraph API
    GW[API Gateway]
    AG[Serviço de Agendamento]
  end

  subgraph Data
    DB[(Banco Relacional - Agendas, Slots, Consultas, Outbox)]
  end

  subgraph Async
    Q[[Fila de Notificações]]
    N[Worker de Notificações]
    SCH[Job de Lembretes 24h]
  end

  EXT[Provedor SMS / E-mail]

  P --> GW
  R --> GW
  GW --> AG
  AG -- transação ACID --> DB
  DB -- outbox --> Q
  SCH --> DB
  SCH --> Q
  Q --> N --> EXT
```

## Desafio

Escalar o sistema para:

* 12 clínicas (3 mil agendamentos/dia)
* 100 clínicas (30 mil agendamentos/dia)
* 1.000 clínicas em vários estados (300 mil agendamentos/dia)
