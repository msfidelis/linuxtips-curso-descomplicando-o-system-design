## Título: Geração e Envio de Arquivos em Lote para Parceiro Externo via FTP

**Nível:** INTERMEDIÁRIO  
**Temas:** Processamento em lote, extração incremental (delta), idempotência, checkpointing, janelas de envio, integração híbrida cloud/on-premise, isolamento entre fluxos online e batch, auditoria

## Resumo do Problema

Um processador de pagamentos recebe via API as solicitações de **ajustes financeiros** de transações com cartão (contestações, reembolsos e cobranças retroativas). Esses registros são gravados em um banco de dados e precisam ser enviados para a **bandeira de cartão** em um arquivo CSV com layout definido por ela.

As regras da bandeira são rígidas:
- O envio só pode ser feito por **FTP**, a partir de **uma única máquina on-premise** homologada (as aplicações rodam em nuvem).
- São permitidos **no máximo 4 envios por dia**, em janelas de horário definidas.
- **Nenhum registro pode ser enviado em duplicidade**, nem pode ficar de fora.

O volume chega a **10 milhões de registros por dia**. Hoje um único script lê toda a tabela, gera o arquivo e envia. Quando a conexão cai no meio do envio, o script recomeça do zero, gerando duplicidades. A leitura pesada da tabela também deixa lenta a API que recebe as solicitações.

## Requisitos Funcionais
- Receber solicitações de ajuste via API e persistir.
- Identificar e extrair apenas os registros **ainda não enviados** (delta).
- Gerar o arquivo CSV no layout da bandeira (cabeçalho, registros, trailer com totais).
- Transferir os arquivos da nuvem para a máquina on-premise.
- Enviar por FTP dentro das 4 janelas diárias.
- Registrar sucesso ou falha de cada lote e de cada registro.
- Processar o **arquivo de retorno** da bandeira (aceitos/rejeitados).
- Retomar envios interrompidos a partir do ponto em que pararam.

## Requisitos Não Funcionais
- **Throughput**: processar e enviar 10 milhões de registros por dia dentro das janelas.
- **Idempotência**: nenhum registro enviado duas vezes, mesmo com retentativas.
- **Isolamento**: o processo de lote não pode afetar a latência da API de recebimento.
- **Resiliência**: tolerar instabilidade de rede entre nuvem e on-premise sem perda de dados.
- **Observabilidade**: alertas quando um atraso puder comprometer o fechamento de uma janela.
- **Auditoria**: saber, para cada registro, em qual arquivo, janela e data foi enviado.

## Restrições
- O envio deve ser feito por uma única máquina on-premise via FTP.
- Limite de 4 envios por dia; uma janela perdida só pode ser recuperada na janela seguinte.
- O layout do arquivo é definido pela bandeira e muda algumas vezes por ano.

## Detalhes e Pistas de Implementação
- Separe **recebimento** (API + banco transacional) de **geração** (job que lê de uma réplica ou de um stream de eventos).
- Atribua cada registro a um **lote** com ID único antes de gerar o arquivo. O estado do registro passa por: pendente → alocado no lote → enviado → confirmado/rejeitado.
- Gere arquivos com **nome determinístico** (data + janela + sequência) para que o reenvio do mesmo lote seja reconhecido.
- Divida em **vários arquivos menores** para permitir checkpoint e retomada por arquivo.
- Transfira da nuvem para o on-premise com **checksum** e confirmação de recebimento.
- A máquina on-premise é um **ponto único de falha**: como mitigar sem violar a homologação (ex.: máquina reserva homologada, procedimento de failover)?

## Extensões / Perguntas de Reflexão (Opcional)
- O que fazer se a bandeira rejeitar o arquivo inteiro por erro no trailer?
- Como garantir que um registro que chegou às 11:59 entre na janela do meio-dia ou na próxima de forma determinística?
- Se o volume dobrar, as 4 janelas ainda são suficientes? Onde está o gargalo: geração, transferência ou FTP?
- Como testar o fluxo sem enviar arquivos reais para a bandeira?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Nuvem
    C[Clientes] --> API[API de Ajustes]
    API --> DB[(Banco Transacional)]
    DB -- réplica / eventos --> GEN[Gerador de Lotes]
    SCH[Agendador de Janelas] --> GEN
    GEN --> LOT[(Controle de Lotes e Estados)]
    GEN --> OS[(Object Storage - arquivos CSV)]
  end

  subgraph On-Premise
    SYNC[Agente de Transferência] --> FTPC[Cliente FTP - máquina homologada]
  end

  OS -- transferência com checksum --> SYNC
  FTPC --> BAND[Bandeira de Cartão]
  BAND -- arquivo de retorno --> FTPC
  FTPC -- confirmações --> LOT
```

## Desafio

Escalar o sistema para:

* 10 milhões de registros por dia
* 50 milhões de registros por dia
* Múltiplas bandeiras com layouts, janelas e protocolos diferentes
