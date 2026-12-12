## Título: Sincronização de Dados entre Sistemas via Change Data Capture (CDC)

**Nível:** INTERMEDIÁRIO  
**Temas:** Change Data Capture, logs de transação, streaming, ordenação por chave, consistência eventual, idempotência, evolução de schema, reprocessamento, desacoplamento

## Resumo do Problema

Uma empresa tem dois sistemas independentes: um **sistema de cadastro de clientes e contratos** (origem) e um **sistema de atendimento** (destino), usado pelo call center e pelo app. O sistema de atendimento precisa de uma cópia atualizada dos dados de clientes, contratos e status para funcionar.

Hoje o sistema de atendimento faz **consultas periódicas** ao banco de origem a cada 5 minutos, o que gera carga alta no banco transacional, defasagem e perda de alterações (registros atualizados duas vezes entre consultas, exclusões que nunca são detectadas). Chamadas síncronas entre os sistemas foram **proibidas** pelo time de segurança, por estarem em redes diferentes.

A proposta é usar **CDC**: ler o log de transações do banco de origem, publicar as alterações em uma plataforma de streaming e ter um serviço consumidor que aplica **regras de transformação** (configuradas por metadados) e atualiza o destino.

## Requisitos Funcionais
- Capturar automaticamente inserções, atualizações e exclusões das tabelas de interesse.
- Rotear mensagens para diferentes tratamentos com base em **regras configuráveis** (tabela, tipo de operação, campos alterados).
- Transformar o modelo de dados da origem para o modelo do destino.
- Persistir o estado no destino.
- Permitir **carga inicial** (snapshot) e **reprocessamento** a partir de um ponto no tempo.
- Expor o atraso (lag) atual da sincronização.

## Requisitos Não Funcionais
- **Latência**: consistência eventual com atraso inferior a **10 segundos** (p95).
- **Ordenação**: eventos de uma mesma entidade devem ser aplicados na ordem em que ocorreram.
- **Resiliência**: retomar o processamento a partir do ponto de falha, sem perder nem duplicar efeitos.
- **Volume**: 2 mil alterações/segundo em média; picos de 20 mil/segundo durante processos em lote noturnos.
- **Impacto mínimo** na origem: nada de consultas pesadas ao banco transacional.
- **Observabilidade**: lag por tabela/partição, mensagens com erro, divergências detectadas.

## Restrições
- Proibido criar **triggers** ou alterar o schema do banco de origem.
- Proibida a comunicação síncrona entre os sistemas.
- O time da origem pode adicionar colunas ou tabelas sem avisar com muita antecedência.

## Detalhes e Pistas de Implementação
- Use a **chave primária** da entidade como chave de particionamento no stream para garantir ordem por entidade.
- Torne a escrita no destino **idempotente** (upsert com versão/posição do log), para que reentregas não causem efeitos errados.
- Avalie como tratar **exclusões** (tombstones) e entidades agregadas que dependem de várias tabelas (ex.: cliente + endereços + contratos).
- Use um **registro de schemas** e defina como o consumidor deve reagir a colunas novas ou removidas.
- Grave a posição de leitura (offset) apenas **depois** de aplicar a alteração no destino.
- Implemente uma **DLQ** para mensagens que falham na transformação, sem bloquear a partição inteira por muito tempo.
- Tenha um job de **reconciliação** periódico (contagens, checksums por faixa de IDs) para detectar divergências silenciosas.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual a diferença entre publicar **eventos de banco** (CDC) e **eventos de domínio** (outbox)? Quando usar cada um?
- Como fazer a carga inicial de 500 milhões de linhas sem perder as alterações que acontecem durante a carga?
- Se uma mensagem envenenada (poison message) travar uma partição, como manter a ordem e ao mesmo tempo seguir em frente?
- Como lidar com uma transação na origem que altera 1 milhão de linhas de uma vez?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  APP[Sistema de Origem] --> SRC[(Banco de Origem)]
  SRC -- log de transações --> CDC[Engine de CDC]
  CDC --> STR[[Streaming - particionado por chave]]
  SR[(Registro de Schemas)] -.-> CDC

  STR --> CONS[Serviço Consumidor]
  CFG[(Regras de Roteamento e Transformação)] --> CONS
  CONS --> DST[(Banco do Sistema de Atendimento)]
  CONS -- falha --> DLQ[[DLQ]]

  REC[Reconciliação Periódica] --> SRC
  REC --> DST
  CONS -.-> OBS[Lag, Erros, Divergências]
```

## Desafio

Escalar o sistema para:

* 1 origem / 1 destino / 2 mil alterações por segundo
* 1 origem / 10 destinos com transformações diferentes
* Plataforma corporativa de CDC com dezenas de bancos de origem e centenas de consumidores
