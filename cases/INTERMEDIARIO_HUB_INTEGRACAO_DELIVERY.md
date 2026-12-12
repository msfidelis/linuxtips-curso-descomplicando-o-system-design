## Título: Hub de Integração com Plataformas de Delivery usando Modelo Canônico

**Nível:** INTERMEDIÁRIO  
**Temas:** Modelo canônico de dados, padrão adapter, webhooks e polling, idempotência, deduplicação, retries com backoff, rate limiting por parceiro, gestão de credenciais, rastreabilidade ponta a ponta

## Resumo do Problema

Uma empresa oferece um **hub de integração** entre plataformas de delivery (marketplaces de comida) e os sistemas das redes de restaurantes (ERPs e sistemas de ponto de venda). O hub recebe os pedidos de cada plataforma, traduz para um **formato único (canônico)** e entrega para o sistema da marca. No caminho inverso, repassa às plataformas as ações da loja: confirmar, cancelar, pedido pronto, despachado, entregue.

Cada plataforma tem sua própria API, formato de dados, regras de autenticação, limites de requisições e forma de notificar pedidos (algumas por **webhook**, outras exigem **polling**). Hoje o hub atende **5 plataformas** e **2 mil lojas**, e cada nova plataforma leva meses para ser integrada.

Incidentes recentes:
- Rajadas de erros 503 de uma plataforma causaram **recusa automática** de pedidos por falta de confirmação no prazo.
- Uma plataforma **bloqueou** o hub por excesso de consultas de detalhe de pedido.
- O mesmo pedido foi **gravado duas vezes** e entregue em duplicidade para a loja.
- **Credenciais** de marcas apareceram em URLs e em logs da ferramenta de observabilidade.
- Mudanças de status foram recusadas pela plataforma por chegarem **fora de ordem**.

## Requisitos Funcionais
- Receber eventos de pedido de cada plataforma via webhook ou polling.
- Buscar o detalhe do pedido e traduzi-lo para o **modelo canônico**.
- Identificar a loja pelo ID que ela tem em cada plataforma.
- Entregar o pedido no endpoint (webhook) do sistema da marca.
- Confirmar o pedido automaticamente quando a loja tiver essa configuração.
- Repassar às plataformas as ações da loja (confirmar, cancelar, pronto, despachado, entregue).
- Permitir incluir novas plataformas **sem reescrever** o núcleo do hub.

## Requisitos Não Funcionais
- **Exatamente uma vez com efeito**: cada evento é processado uma única vez, mesmo que chegue repetido.
- **Prazo**: confirmar pedidos dentro da janela exigida por cada plataforma (alguns minutos).
- **Resiliência**: sobreviver a quedas temporárias da plataforma ou do sistema da marca sem perder eventos.
- **Isolamento**: problemas com uma plataforma ou uma marca não podem afetar as demais.
- **Segurança**: credenciais isoladas por marca, criptografadas e nunca expostas em logs, URLs ou respostas.
- **Rastreabilidade**: seguir um pedido de ponta a ponta pelos logs e traces.
- **Volume**: 300 mil pedidos/dia, com picos de 10x no almoço e jantar de domingo.

## Restrições
- As APIs das plataformas e dos sistemas das marcas estão fora do controle da empresa.
- Os termos de uso das plataformas impõem limites de requisições e regras de uso.
- Dados de consumidores finais são pessoais (LGPD).

## Detalhes e Pistas de Implementação
- Crie **adapters** por plataforma (entrada e saída) e um núcleo que só conhece o **modelo canônico**. Considere usar um padrão aberto de mercado como base do modelo.
- Responda rapidamente ao webhook (aceitar e enfileirar) e processe de forma assíncrona.
- Use o ID do pedido na plataforma + tipo de evento como **chave de deduplicação**, com armazenamento persistente (não só cache).
- Aplique **rate limiting por plataforma e por credencial**, e cache para o detalhe do pedido.
- Garanta **ordem por pedido** nas mudanças de status (fila particionada pelo ID do pedido).
- Use **circuit breaker** por plataforma e por endpoint de marca, com filas de retry separadas.
- Guarde credenciais em um **cofre de segredos** e aplique mascaramento automático nos logs.

## Extensões / Perguntas de Reflexão (Opcional)
- O que fazer quando a plataforma está fora do ar e o prazo de confirmação está acabando?
- Como versionar o modelo canônico sem quebrar marcas que já consomem a versão anterior?
- Uma plataforma muda o formato da API sem aviso. Como detectar e conter o impacto?
- Como dar visibilidade para a marca sobre pedidos que falharam?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  P1[Plataforma A - webhook] --> IN[Adapters de Entrada]
  P2[Plataforma B - polling] --> IN
  IN --> DED{Deduplicação}
  DED --> Q[[Fila de Pedidos - particionada por pedido]]
  Q --> CORE[Núcleo - Modelo Canônico]
  CORE --> MAP[(Mapeamento Loja x Plataforma)]
  CORE --> DB[(Estado dos Pedidos)]
  CORE --> OUTM[Entrega para Marcas]
  OUTM --> M[Sistemas das Marcas]

  M -- ações da loja --> ACT[API de Ações]
  ACT --> Q2[[Fila de Ações - ordenada por pedido]]
  Q2 --> OUTP[Adapters de Saída + Rate Limit + Circuit Breaker]
  OUTP --> P1
  OUTP --> P2

  VAULT[(Cofre de Credenciais)] -.-> IN
  VAULT -.-> OUTP
```

## Desafio

Escalar o sistema para:

* 5 plataformas / 2 mil lojas / 300 mil pedidos por dia
* 15 plataformas / 20 mil lojas / 3 milhões de pedidos por dia
* Expansão para outros países com plataformas e regulações diferentes
