# API de Cotação de Moedas com Cache para App de Viagens

**Nível:** básico  
**Tema(s):** estratégias de cache, TTL, cache-aside, integração com API externa, fallback, custo por requisição  
**Resumo do problema:**  
Um aplicativo de planejamento de viagens exibe a conversão de preços para a moeda local do usuário em todas as telas (hotéis, passeios, restaurantes). Hoje cada tela chama diretamente um **provedor externo de cotações**, que cobra **por requisição** e tem limite de **60 chamadas por minuto** no plano contratado. Com o crescimento do app (cerca de 50 mil usuários ativos por dia), a conta do provedor explodiu, o limite é atingido nos horários de pico e o app começa a exibir erros de conversão.

O time precisa criar uma **API interna de cotações** que centralize o acesso ao provedor, use **cache** de forma inteligente e continue respondendo mesmo quando o provedor estiver fora do ar.

## Requisitos Funcionais
- Expor `GET /api/rates?base=BRL&symbols=USD,EUR,JPY` retornando as cotações e o **horário da última atualização**.
- Expor `GET /api/convert?from=USD&to=BRL&amount=150.00` retornando o valor convertido.
- Suportar ao menos **30 moedas** mais usadas por turistas.
- Indicar na resposta se o valor está **atualizado** ou é **stale** (servido do cache após falha do provedor).
- Permitir que o time de produto **force a atualização** de uma moeda via endpoint administrativo.
- Opcional: histórico diário das cotações dos últimos 30 dias para gráficos simples.

## Requisitos Não Funcionais
- **Latência**: p95 < 50 ms para `/rates` e `/convert`.
- **Atualização**: cotações podem ter até **5 minutos** de defasagem em condições normais.
- **Disponibilidade**: 99,9% mensal, **independente** da disponibilidade do provedor externo.
- **Custo**: no máximo **1 chamada por minuto** ao provedor, qualquer que seja o tráfego do app.
- **Precisão**: valores monetários sem erro de ponto flutuante (decimal ou inteiros em centavos).
- **Observabilidade**: hit ratio do cache, idade da cotação servida, chamadas ao provedor por minuto, erros do provedor.

## Restrições
- O provedor externo não oferece webhook nem streaming: só consulta síncrona via HTTP.
- O orçamento não comporta um plano superior do provedor.
- O app mobile não pode chamar o provedor diretamente (a chave de API não pode ficar no cliente).

## Detalhes e Pistas de Implementação
- Compare **cache-aside** (busca no provedor no cache miss) com **refresh-ahead** (um job atualiza o cache antes de expirar). Qual dos dois garante o limite de 1 chamada/minuto?
- Busque **todas as moedas em uma única chamada** ao provedor (base única) e calcule as conversões cruzadas localmente.
- Use **dois TTLs**: um "soft" (5 min, considerado fresco) e um "hard" (ex.: 24h, ainda servível como stale em caso de falha).
- Proteja contra **cache stampede**: o que acontece se 500 requisições chegam no exato momento em que a chave expira?
- Avalie cache **local em memória** em cada instância versus **cache distribuído** (Redis). Com 3 réplicas da API, quantas chamadas ao provedor cada abordagem gera?
- Adicione `Cache-Control` nas respostas para que CDN e app também possam cachear.

## Extensões / Perguntas de Reflexão (Opcional)
- Se o provedor ficar 2 dias fora do ar, até quando é aceitável servir valores antigos? Quem decide isso: engenharia ou produto?
- Como deixar claro para o usuário final que o valor exibido é uma estimativa?
- Vale a pena ter um **segundo provedor** como fallback? Como lidar com divergência de valores entre eles?
- Como o cache se comporta se o app crescer 100x? O gargalo muda de lugar?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Client
    APP[App Mobile / Web]
  end

  subgraph Edge
    CDN[CDN / Cache HTTP]
  end

  subgraph API
    RAPI[API de Cotações]
    LC[Cache Local em Memória]
  end

  subgraph Data
    RC[(Cache Distribuído Redis)]
    DB[(Histórico Diário)]
  end

  subgraph Jobs
    RF[Job de Refresh 1x/min]
  end

  EXT[Provedor Externo de Cotações]

  APP -- GET /rates, /convert --> CDN --> RAPI
  RAPI --> LC
  LC -- miss --> RC
  RF -- 1 chamada/min --> EXT
  RF -- grava cotações --> RC
  RF -- snapshot diário --> DB
```

## Desafio

Escalar a API para:

* 100 RPS
* 1.000 RPS
* 10.000 RPS
* 100.000 RPS (com o limite de 1 chamada/minuto ao provedor mantido)
