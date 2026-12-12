## Título: Perfis Públicos de uma Rede Profissional com SEO e Renderização Híbrida

**Nível:** INTERMEDIÁRIO  
**Temas:** Renderização no servidor (SSR), SPA, geração estática incremental, CDN, cache de páginas, invalidação, BFF, separação entre dados públicos e privados, escalabilidade de leitura

## Resumo do Problema

Uma rede social profissional permite que pessoas criem perfis com experiências, cargos e formação, e que empresas tenham páginas institucionais listando seus profissionais. Uma parte importante da aquisição de usuários vem de **buscadores**: quando alguém pesquisa o nome de uma pessoa ou empresa, a página pública do perfil deve aparecer bem posicionada e carregar rápido.

Hoje toda a aplicação web é uma **SPA** renderizada no navegador. Os buscadores indexam mal as páginas, o tempo de carregamento em celulares é alto e cada visita anônima gera várias chamadas à API. Ao mesmo tempo, a área autenticada (editar perfil, ver quem visitou, mensagens) precisa continuar dinâmica e rica.

A plataforma tem **40 milhões de perfis**, dos quais 25 milhões são públicos, e recebe **150 milhões de visualizações de perfis públicos por dia**, grande parte de robôs de buscadores.

## Requisitos Funcionais
- Perfis de profissionais e páginas de empresas.
- Profissionais associam experiências a empresas; a página da empresa lista os profissionais relacionados.
- Visualização **pública** sem login (com campos controlados pelo dono do perfil) e visualização **autenticada** com mais informações.
- Acesso por web e aplicativos móveis com dados consistentes.
- Alterações no perfil refletidas na página pública em poucos minutos.

## Requisitos Não Funcionais
- **SEO**: HTML completo na primeira resposta para páginas públicas, com metadados e dados estruturados.
- **Latência**: Largest Contentful Paint < 2,5 s em 4G; TTFB p95 < 200 ms em páginas públicas.
- **Escala de leitura**: 150 milhões de visualizações/dia, com picos de 5x.
- **Disponibilidade**: 99,9%; páginas públicas devem continuar acessíveis se a API estiver degradada.
- **Privacidade**: campos privados nunca podem aparecer no HTML público, nem em cache compartilhado.
- **Custo**: a maior parte das visitas anônimas deve ser atendida sem chegar à origem.

## Restrições
- A área autenticada continua sendo uma SPA.
- O dono do perfil pode tornar o perfil privado a qualquer momento, e isso precisa ser respeitado rapidamente.
- A solução não deve depender de recursos proprietários de um único provedor de CDN.

## Detalhes e Pistas de Implementação
- Compare **SSR sob demanda**, **geração estática** e **geração estática incremental** (revalidação por tempo ou evento) para as páginas públicas.
- Coloque as páginas públicas atrás de uma **CDN** com chave de cache que **não** varie por usuário. Usuários logados recebem uma versão diferente (sem cache compartilhado).
- Crie uma **projeção pública** do perfil (somente campos públicos), separada do modelo completo, para eliminar o risco de vazamento.
- Use **eventos de alteração** do perfil para invalidar (purge) a CDN e regenerar a página.
- Um **BFF** pode atender web e mobile com contratos diferentes, sobre os mesmos serviços de domínio.
- A lista de profissionais na página da empresa pode ser **paginada** e cacheada separadamente.
- Gere **sitemaps** de forma incremental para ajudar a indexação.

## Extensões / Perguntas de Reflexão (Opcional)
- Como tratar o perfil que fica privado: purge imediato ou TTL curto? E as cópias já indexadas pelos buscadores?
- Como lidar com robôs abusivos que fazem scraping dos perfis?
- Uma empresa com 300 mil funcionários tem a página "quente". Como evitar que cada alteração de um funcionário invalide a página inteira?
- Como medir o impacto da mudança no tráfego vindo de buscadores?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  V[Visitantes e Buscadores] --> CDN[CDN - páginas públicas]
  L[Usuários Logados - SPA] --> BFFW[BFF Web]
  M[Apps Móveis] --> BFFM[BFF Mobile]

  CDN -- miss --> SSR[Renderização SSR / Incremental]
  SSR --> PUB[(Projeção Pública de Perfis)]

  BFFW --> PROF[Serviço de Perfis]
  BFFM --> PROF
  PROF --> DB[(Perfis Completos)]
  PROF -- perfil.alterado --> BUS[[Eventos]]
  BUS --> PROJ[Projetor Público]
  PROJ --> PUB
  BUS --> PURGE[Invalidação de CDN]
  PURGE --> CDN
  BUS --> SM[Gerador de Sitemaps]
```

## Desafio

Escalar o sistema para:

* 25 milhões de perfis públicos / 150 milhões de visualizações por dia
* 250 milhões de perfis públicos / 1,5 bilhão de visualizações por dia
* Operação global com páginas em vários idiomas e regiões
