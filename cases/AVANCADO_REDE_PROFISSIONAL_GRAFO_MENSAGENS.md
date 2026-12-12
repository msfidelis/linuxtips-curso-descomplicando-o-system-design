## Título: Rede Profissional — Grafo de Conexões, Sugestões e Mensagens Diretas

**Nível:** AVANÇADO  
**Temas:** Modelagem de grafos, sharding de grafo social, cálculo de conexões em comum, recomendação em lote e em tempo real, mensageria em tempo real, WebSocket, ordenação de mensagens, notificações, privacidade

## Resumo do Problema

Uma rede social profissional tem **200 milhões de usuários**, dos quais **40 milhões ativos por dia**. Além do feed (tratado em outro case), três funcionalidades concentram a maior parte dos problemas de escala:

1. **Grafo de conexões**: usuários se conectam (relação bidirecional, com convite e aceite) e seguem perfis. Cada perfil exibe "conexões em comum" e o grau de distância (1º, 2º, 3º grau) com quem está vendo.
2. **Sugestões de conexão** ("pessoas que você talvez conheça"): baseadas em conexões em comum, empresas e escolas em comum, localização aproximada e contatos importados.
3. **Mensagens diretas**: conversas 1:1 e em grupo, com indicação de leitura, entrega em tempo real na web e no celular, e notificações push para quem está offline.

O sistema atual guarda o grafo em um banco relacional com uma tabela de arestas. Calcular "conexões em comum" e "2º grau" virou consultas de vários segundos, e as sugestões são calculadas por um job semanal que demora 3 dias. O chat usa polling a cada 5 segundos e gera **40% de todas as requisições** da plataforma.

## Requisitos Funcionais
- Enviar, aceitar e recusar convites de conexão; seguir e deixar de seguir.
- Exibir conexões em comum e grau de distância entre dois usuários.
- Sugerir novas conexões relevantes, atualizadas após eventos importantes (ex.: nova conexão, mudança de emprego).
- Mensagens 1:1 e em grupo (até 50 participantes), com histórico, status de entrega e leitura.
- Notificações de convites, mensagens e atividades relevantes.
- Bloquear usuários e controlar quem pode enviar mensagens.

## Requisitos Não Funcionais
- **Grafo**: consulta de conexões em comum e grau p95 < 100 ms.
- **Sugestões**: atualizadas em até 1 hora após um evento relevante; leitura p95 < 150 ms.
- **Mensagens**: entrega p95 < 500 ms para usuários online; nenhuma mensagem perdida; ordem consistente dentro da conversa.
- **Volume**: 2 bilhões de conexões; 300 milhões de mensagens/dia; 8 milhões de conexões WebSocket simultâneas no pico.
- **Disponibilidade**: 99,95% para mensagens; degradação aceitável nas sugestões.
- **Privacidade**: mensagens criptografadas em repouso; regras de visibilidade do grafo respeitadas.
- **Custo**: cálculo de recomendações dentro de um orçamento fixo de processamento.

## Restrições
- Algumas pessoas têm dezenas de milhares de conexões (recrutadores, influenciadores), criando super-nós.
- Nem tudo precisa ser em tempo real: o time aceita sugestões com algum atraso.
- Feed, grafo e chat devem evoluir de forma desacoplada.

## Detalhes e Pistas de Implementação
- **Grafo**: compare um banco de grafos dedicado, um modelo de **listas de adjacência** em um key-value particionado por usuário e o banco relacional atual com cache.
- Conexões em comum = interseção de duas listas de adjacência. Avalie **cache** das listas, **bloom filters** e limites para super-nós.
- **Sugestões**: combine um cálculo **em lote** (amigos de amigos, ranqueados) com **atualizações incrementais** disparadas por eventos. Guarde o resultado pronto (modelo de leitura).
- **Mensagens**: use conexões persistentes (WebSocket) com uma camada de **gateways de conexão** e um **registro de presença** (qual gateway segura a conexão de qual usuário).
- Particione as conversas por **ID da conversa**; use um número de sequência por conversa para ordenar mensagens.
- Armazene mensagens em um banco otimizado para escrita e leitura por intervalo (por conversa, ordenado por tempo).
- Para usuários offline, publique em uma fila de **notificações push**, com agregação para não enviar 50 pushes seguidos.

## Extensões / Perguntas de Reflexão (Opcional)
- Como recalcular o grau de distância de 3º grau sem explodir a quantidade de leituras?
- Como garantir que uma mensagem enviada de dois dispositivos do mesmo usuário apareça na ordem correta?
- Como implementar criptografia ponta a ponta e o que isso impede (busca, moderação)?
- O que acontece quando um gateway com 200 mil conexões WebSocket cai?
- Como evitar que as sugestões exponham relações que o usuário configurou como privadas?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Web / Mobile] --> GW[API Gateway / BFF]
  U <-- WebSocket --> CG[Gateways de Conexão]

  GW --> GS[Serviço de Grafo]
  GS --> ADJ[(Listas de Adjacência - particionadas por usuário)]
  GS --> GC[(Cache de Adjacência)]
  GS -- conexao.criada --> BUS[[Eventos]]

  BUS --> RINC[Sugestões Incrementais]
  BATCH[Job em Lote - amigos de amigos] --> SUG[(Sugestões Prontas)]
  RINC --> SUG
  GW --> SUG

  CG --> MSG[Serviço de Mensagens]
  MSG --> MDB[(Mensagens - por conversa, ordenadas)]
  MSG --> PRES[(Registro de Presença)]
  MSG -- destinatário online --> CG
  MSG -- destinatário offline --> NQ[[Fila de Notificações]]
  NQ --> PUSH[Serviço de Push]
```

## Desafio

Escalar o sistema para:

* 40 milhões de usuários ativos/dia / 300 milhões de mensagens por dia
* 150 milhões de usuários ativos/dia / 1 bilhão de mensagens por dia
* Operação em múltiplas regiões com residência de dados de mensagens por país
