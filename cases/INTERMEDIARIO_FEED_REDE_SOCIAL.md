## Título: Timeline de Rede Social Profissional (Fan-out on Write vs. Fan-out on Read)

**Nível:** INTERMEDIÁRIO  
**Temas:** Fan-out, cache, CQRS, modelos de leitura materializados, hot keys, consistência eventual, paginação por cursor, mensageria

## Resumo do Problema

Uma rede social voltada para profissionais de tecnologia tem **8 milhões de usuários cadastrados** e **1,5 milhão de usuários ativos por dia**. Cada usuário segue, em média, 200 perfis, e a tela principal do app é a **timeline**: as publicações mais recentes de quem ele segue, ordenadas por data, com paginação infinita.

Hoje a timeline é montada **em tempo de leitura** com uma query que faz `JOIN` entre seguidores e publicações. Com o crescimento da base, essa query passou de 80 ms para mais de 4 segundos nos horários de pico, e o banco principal opera perto de 90% de CPU.

Para complicar, a plataforma tem cerca de **2 mil perfis "influenciadores"** com mais de 500 mil seguidores cada. Uma única publicação deles precisa aparecer na timeline de centenas de milhares de pessoas.

O desafio é redesenhar a geração e leitura da timeline para que ela seja **rápida, barata e escalável**, aceitando consistência eventual.

## Requisitos Funcionais
- Publicar posts com texto, imagens e links.
- Seguir e deixar de seguir perfis.
- Exibir a **timeline** de um usuário em ordem cronológica reversa, com paginação infinita.
- Remover posts excluídos ou de perfis bloqueados da timeline.
- Exibir contadores de curtidas e comentários em cada post.
- Ao deixar de seguir um perfil, seus posts devem sumir das próximas páginas carregadas.

## Requisitos Não Funcionais
- **Latência de leitura**: p95 < 200 ms para carregar a primeira página da timeline.
- **Latência de propagação**: um post novo deve aparecer na timeline dos seguidores em até **10 segundos** (p95), incluindo influenciadores.
- **Volume**: ~3 milhões de posts/dia; ~150 milhões de leituras de timeline/dia; picos de 5x às 9h e 18h.
- **Disponibilidade**: 99,9% para leitura da timeline; a publicação pode degradar sem derrubar a leitura.
- **Consistência**: eventual para timeline e contadores; forte para a criação do post em si.
- **Custo**: o armazenamento de timelines pré-computadas não pode crescer sem limite.

## Restrições
- O banco relacional atual continua sendo a **fonte da verdade** de posts e relações de seguir.
- Não é aceitável remover a funcionalidade de seguir influenciadores ou limitar o número de seguidores.

## Detalhes e Pistas de Implementação
- **Fan-out on write**: ao publicar, insere-se o ID do post na timeline materializada de cada seguidor. Leitura muito barata, escrita cara.
- **Fan-out on read**: a timeline é montada ao ler, buscando os posts recentes de cada perfil seguido. Escrita barata, leitura cara.
- **Modelo híbrido**: fan-out on write para perfis comuns e fan-out on read (merge na leitura) apenas para influenciadores.
- Armazene somente **IDs** na timeline materializada (ex.: sorted set no Redis limitado aos últimos 800 itens) e **hidrate** os posts em lote com cache.
- Use **paginação por cursor** (timestamp + ID) em vez de offset.
- Contadores de curtidas podem ser agregados de forma assíncrona e servidos de cache, separados do post.
- Considere **não materializar** timelines de usuários inativos há mais de 30 dias e reconstruí-las sob demanda.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual o limite de seguidores a partir do qual um perfil deve ser tratado como influenciador? Esse limite deve ser fixo?
- Como tratar a **exclusão** de um post que já foi distribuído para 2 milhões de timelines?
- O que acontece se a fila de fan-out acumular 30 minutos de atraso? Como priorizar?
- Como evoluir de ordem cronológica para uma timeline **ranqueada por relevância**?
- Como particionar as timelines materializadas quando não couberem mais em um único cluster de cache?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[App / Web] --> GW[API Gateway]

  GW -- POST /posts --> PS[Serviço de Posts]
  GW -- GET /timeline --> TS[Serviço de Timeline]

  PS --> PDB[(Banco de Posts - fonte da verdade)]
  PS -- post.created --> BUS[[Mensageria]]

  BUS --> FO[Workers de Fan-out]
  FO --> GR[(Grafo de Seguidores)]
  FO -- perfis comuns --> TL[(Timelines Materializadas - Cache)]

  TS --> TL
  TS -- merge influenciadores --> CEL[(Posts Recentes de Influenciadores - Cache)]
  TS -- hidratação em lote --> PC[(Cache de Posts)]
  PC -- miss --> PDB

  BUS --> CNT[Agregador de Contadores]
  CNT --> PC
```

## Desafio

Escalar o sistema para:

* 1,5 milhão de usuários ativos/dia
* 15 milhões de usuários ativos/dia
* 150 milhões de usuários ativos/dia em múltiplas regiões
