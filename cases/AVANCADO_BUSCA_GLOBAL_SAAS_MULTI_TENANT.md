## Título: Busca Global com Permissão por Registro em SaaS Multi-Tenant

**Nível:** AVANÇADO  
**Temas:** Motores de busca, indexação assíncrona, CDC, controle de acesso em nível de registro (row-level security), sharding, multi-tenancy, ranqueamento, custo de infraestrutura

## Resumo do Problema

Uma plataforma SaaS B2B de gestão comercial (CRM e vendas) tem uma funcionalidade de **busca global**: o usuário digita um termo e o sistema pesquisa ao mesmo tempo em **8 entidades** (clientes, negócios, cotações, pedidos, contatos, documentos, tarefas, produtos).

O backend é um monolito em um framework legado com um **banco relacional shardado** em várias instâncias (cada conta fica em um shard). O controle de acesso é feito **por registro**: cada usuário só enxerga os registros que tem permissão de ver (por equipe, região, dono do registro ou compartilhamento explícito). A busca hoje é feita direto no banco, com `LIKE '%termo%'` em várias tabelas.

Para contas grandes (centenas de milhares de registros por entidade), as consultas **estouram o timeout**, gerando reclamações e chamados de suporte. Um motor de busca dedicado já foi cogitado, mas **descartado por custo** em uma avaliação anterior.

## Requisitos Funcionais
- Busca textual simultânea em múltiplas entidades, com resultados agrupados por tipo.
- **Controle de acesso por registro** preservado nos resultados (o usuário nunca vê nem a existência de um registro sem permissão).
- Ranqueamento por relevância: match exato > prefixo > parcial; registros recentes e do próprio usuário com boost.
- Busca em um campo específico ou em todos os campos pesquisáveis.
- Autocomplete com os principais resultados enquanto o usuário digita.

## Requisitos Não Funcionais
- **Latência**: p95 < 1 s para a busca completa; p95 < 200 ms para autocomplete.
- **Escalabilidade**: contas com até 5 milhões de registros somando todas as entidades; 20 mil contas.
- **Disponibilidade**: 99,9%; a busca é uma funcionalidade central.
- **Consistência**: eventual entre escrita e resultado de busca (até 30 s), mas **alterações de permissão** devem valer em até 5 s.
- **Custo**: viabilidade econômica comprovada (custo por conta compatível com o preço do plano).

## Restrições
- O monolito continua sendo a fonte da verdade, mas a busca pode ser um serviço separado em stack moderna.
- O modelo de permissão por registro é regra de negócio inegociável.
- O banco é shardado em múltiplas instâncias, o que complica a indexação centralizada.

## Detalhes e Pistas de Implementação
- Compare: **índices de texto do próprio banco** (full-text, trigramas) em cada shard vs. **motor de busca dedicado**. Considere o custo real das duas opções, incluindo o custo dos timeouts atuais.
- Para alimentar o índice, use **CDC** de cada shard ou eventos de domínio publicados pelo monolito.
- Estratégias para permissões:
  1. **Indexar as permissões** junto do documento (lista de equipes/usuários com acesso) e filtrar na consulta.
  2. **Pós-filtrar** os resultados consultando o serviço de permissões (risco de páginas vazias e latência).
  3. Modelo híbrido: filtros grosseiros no índice e verificação fina nos top N resultados.
- Mudança de permissão de uma equipe pode afetar milhões de documentos. Como reindexar sem atraso?
- Avalie **um índice por conta grande** e **índices compartilhados** para contas pequenas (tenancy no índice).
- Faça a busca nas 8 entidades em **paralelo** com timeout por entidade e retorne o que estiver pronto.

## Extensões / Perguntas de Reflexão (Opcional)
- Como garantir que um bug na sincronização não exponha registros de outro tenant?
- Qual o impacto do volume de reindexação quando uma conta grande é migrada de shard?
- Como medir a qualidade da relevância (cliques, posição do resultado clicado)?
- Faz sentido usar busca semântica (embeddings) para documentos? Qual o custo adicional?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Usuário] --> MONO[Monolito Legado]
  U -- busca --> SAPI[Serviço de Busca]

  MONO --> S1[(Shard 1)]
  MONO --> S2[(Shard 2)]
  MONO --> SN[(Shard N)]

  S1 -- CDC --> STR[[Stream de Alterações]]
  S2 -- CDC --> STR
  SN -- CDC --> STR
  MONO -- permissão.alterada --> STR

  STR --> IDXR[Indexador + Enriquecimento de Permissões]
  IDXR --> PERM[(Modelo de Permissões)]
  IDXR --> IDX[(Índice de Busca - por tenant)]

  SAPI --> PERM
  SAPI --> IDX
```

## Desafio

Escalar o sistema para:

* 20 mil contas / maior conta com 5 milhões de registros
* 100 mil contas / maior conta com 50 milhões de registros
* Busca unificada entre a plataforma e integrações externas (e-mails, arquivos em nuvem) com as mesmas regras de permissão
