# Serviço Interno de Feature Flags

**Nível:** básico  
**Tema(s):** cache, propagação de configuração, consistência eventual, polling vs. push, SDKs, estratégias de deploy  
**Resumo do problema:**  
Uma empresa de software com **40 microsserviços** e times trabalhando em paralelo quer desacoplar **deploy** de **release**. Hoje, para ligar ou desligar uma funcionalidade, é preciso alterar variáveis de ambiente e fazer um novo deploy, o que leva até 40 minutos. Em incidentes, desligar uma funcionalidade problemática é lento demais.

O objetivo é construir um **serviço interno de feature flags** simples, que permita ligar e desligar funcionalidades em tempo de execução, liberar para um **percentual de usuários** e manter **histórico** de alterações, sem se tornar um ponto único de falha para os serviços que o consultam.

## Requisitos Funcionais
- Criar, editar e remover flags com **nome**, **descrição**, **dono** e **ambiente** (dev, staging, produção).
- Tipos de flag: **booleana** (on/off) e **rollout percentual** (ex.: 10% dos usuários).
- Regras de segmentação simples: lista de IDs de usuários, país ou plano do cliente.
- **Avaliação** da flag para um contexto (ex.: `userId`, `country`) com resultado **determinístico** (o mesmo usuário sempre cai no mesmo grupo).
- **Auditoria**: quem alterou, quando, valor antigo e novo.
- **Kill switch**: desligar uma flag deve chegar a todos os serviços rapidamente.

## Requisitos Não Funcionais
- **Latência de avaliação**: < 1 ms dentro da aplicação (sem chamada de rede por avaliação).
- **Propagação**: alterações visíveis em todos os serviços em até **30 segundos**.
- **Disponibilidade**: se o serviço de flags cair, as aplicações devem **continuar funcionando** com o último valor conhecido ou um valor padrão.
- **Volume**: ~40 serviços, ~800 pods, ~500 flags ativas, milhões de avaliações por minuto.
- **Segurança**: apenas usuários autorizados alteram flags de produção; tokens de leitura separados dos de escrita.
- **Observabilidade**: quantas vezes cada flag foi avaliada, por qual serviço, e flags que não são avaliadas há mais de 30 dias (candidatas a remoção).

## Restrições
- O time de plataforma tem 2 pessoas; a solução deve ser simples de operar.
- Nem todos os serviços estão na mesma linguagem (Go, Java e Node.js).

## Detalhes e Pistas de Implementação
- Distribua as flags para as aplicações por meio de um **SDK** que mantém uma **cópia local em memória** e avalia localmente.
- Compare **polling** periódico (ex.: a cada 15s, com `ETag`/`If-None-Match`) com **push** (SSE/WebSocket). Qual é mais simples e qual é mais rápido?
- Para rollout percentual determinístico, use **hash** de `flagKey + userId` módulo 100.
- Uma **CDN** ou um arquivo de snapshot em object storage pode servir a configuração para centenas de pods sem sobrecarregar o banco.
- Defina o comportamento quando o SDK inicia **sem conseguir** buscar as flags: valor padrão no código, snapshot embarcado ou falha no startup?

## Extensões / Perguntas de Reflexão (Opcional)
- Como evitar que flags antigas se acumulem como **dívida técnica**?
- Como usar flags para fazer **canary release** e rollback automático baseado em métricas de erro?
- Qual o risco de avaliar flags **no front-end** (browser/app)? O que não deve ir para o cliente?
- Como garantir que duas flags relacionadas mudem **juntas**?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Admin
    UI[Painel de Flags]
  end

  subgraph FlagService[Serviço de Flags]
    API[API de Gestão]
    DB[(Banco de Flags + Auditoria)]
    PUB[Publicador de Snapshot]
  end

  subgraph Distribuição
    OS[(Snapshot JSON - Object Storage)]
    CDN[CDN]
  end

  subgraph Apps[Microsserviços]
    S1[Serviço A + SDK cache local]
    S2[Serviço B + SDK cache local]
    S3[Serviço N + SDK cache local]
  end

  UI --> API --> DB
  API -- alteração --> PUB --> OS --> CDN
  S1 -- polling 15s / ETag --> CDN
  S2 -- polling 15s / ETag --> CDN
  S3 -- polling 15s / ETag --> CDN
  S1 -. métricas de avaliação .-> API
```

## Desafio

Escalar o sistema para:

* 40 serviços / 800 pods
* 400 serviços / 8.000 pods
* 4.000 serviços / 80.000 pods em múltiplas regiões
