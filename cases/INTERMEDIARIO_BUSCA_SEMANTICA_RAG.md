## Título: Busca em Linguagem Natural sobre Documentos Corporativos com RAG

**Nível:** INTERMEDIÁRIO  
**Temas:** RAG (Retrieval-Augmented Generation), embeddings, banco vetorial, pipelines de ingestão assíncronos, controle de acesso em documentos, cache semântico, controle de custo de inferência, observabilidade

## Resumo do Problema

Uma empresa de médio porte tem um acervo de cerca de **2 milhões de documentos** (políticas internas, contratos, manuais técnicos, atas, base de conhecimento do suporte) em formatos variados: PDF, HTML, texto e planilhas. Os funcionários perdem muito tempo procurando informações, e a busca atual por palavra-chave retorna resultados pouco relevantes.

A empresa quer uma busca em **linguagem natural**: o usuário faz uma pergunta e recebe uma **resposta gerada** por um modelo de linguagem, acompanhada das **citações** dos trechos usados. O fluxo é:
1. **Ingestão**: os documentos são extraídos, divididos em trechos (chunks), transformados em **embeddings** e indexados.
2. **Consulta**: a pergunta vira embedding, os trechos mais relevantes são buscados no índice vetorial, um contexto é montado e enviado ao modelo generativo.

Os desafios são manter o índice **atualizado** mesmo com grandes cargas de ingestão, responder com **baixa latência** em horários de pico, **respeitar as permissões** de cada documento e manter o **custo** de inferência sob controle.

## Requisitos Funcionais
- Upload e ingestão de documentos em múltiplos formatos; atualização e exclusão de documentos já indexados.
- Extração de texto, divisão em trechos e geração de embeddings.
- Busca em linguagem natural com resposta gerada e **citações** (documento, página, trecho).
- **Respeitar permissões**: um usuário nunca recebe resposta baseada em documento que não pode ler.
- API e interface web para consulta.
- Feedback do usuário sobre a qualidade da resposta (útil / não útil).

## Requisitos Não Funcionais
- **Latência**: p95 ≤ 3 s para a resposta completa; primeiro token em até 1 s (streaming).
- **Atualização do índice**: documento disponível para busca em até 10 minutos após o upload.
- **Volume**: 5 mil usuários, pico de 50 consultas/segundo; ingestão de até 100 mil documentos novos em um dia (migrações em lote).
- **Disponibilidade**: 99,9%.
- **Segurança**: criptografia em trânsito e repouso; documentos sensíveis não podem ser enviados a serviços externos sem garantias de conformidade.
- **Custo**: orçamento mensal fixo para embeddings e geração; alerta e degradação ao se aproximar do limite.
- **Observabilidade**: latência por etapa (busca, montagem de contexto, geração), custo por consulta, taxa de respostas sem citação.

## Restrições
- O índice vetorial não pode guardar informações brutas que violem a LGPD ou políticas internas.
- O modelo generativo deve operar dentro da política corporativa de dados (sem transferência para ambientes não aprovados).
- Ingestões em massa não podem degradar a experiência de consulta.

## Detalhes e Pistas de Implementação
- Separe o **pipeline de ingestão** (filas e workers, escala independente) do **caminho de consulta**.
- Use **prioridade** na ingestão: atualizações de documentos existentes antes de cargas em massa.
- Guarde as **permissões como metadados** no índice e filtre na busca vetorial (pré-filtro), em vez de filtrar depois da geração.
- Combine **busca híbrida** (vetorial + palavra-chave) e uma etapa de **reranking** para melhorar a relevância.
- Aplique **cache** em camadas: embeddings de perguntas frequentes, resultados de busca e, com cuidado, respostas para perguntas idênticas com o mesmo escopo de permissão.
- Use **hash do conteúdo** do trecho para não gerar embeddings novamente quando o documento mudar pouco.
- Defina uma estratégia de **versionamento do índice** para trocar o modelo de embeddings sem downtime (índice novo em paralelo + virada).

## Extensões / Perguntas de Reflexão (Opcional)
- Qual o tamanho ideal de chunk? Como medir o impacto dessa escolha na qualidade?
- Como evitar que o modelo "invente" respostas quando a busca não encontra nada relevante?
- Como lidar com um documento cuja permissão muda depois de indexado?
- Como usar o mesmo pipeline para gerar **recomendações** (ex.: documentos relacionados) sem chamar o modelo generativo?
- Quando vale rodar modelos próprios em vez de usar uma API externa?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Ingestão
    UP[Upload / Conectores] --> OS[(Object Storage)]
    UP --> QI[[Fila de Ingestão - prioridades]]
    QI --> EX[Extração de Texto]
    EX --> CH[Chunking]
    CH --> EMB[Geração de Embeddings]
    EMB --> VDB[(Banco Vetorial + metadados de permissão)]
    CH --> META[(Metadados e Trechos)]
  end

  subgraph Consulta
    U[Usuário] --> API[API de Busca]
    API --> AUTHZ[Permissões do Usuário]
    API --> CACHE[(Cache)]
    API --> RET[Recuperação Híbrida + Reranking]
    RET --> VDB
    RET --> META
    API --> LLM[Modelo Generativo]
    LLM -- resposta + citações --> U
  end

  API -.-> OBS[Custo, Latência, Feedback]
```

## Desafio

Escalar o sistema para:

* 2 milhões de documentos / 50 consultas por segundo
* 20 milhões de documentos / 500 consultas por segundo
* Produto SaaS multi-tenant com milhares de empresas e acervos isolados
