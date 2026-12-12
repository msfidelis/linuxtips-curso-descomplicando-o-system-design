## Título: Isolamento de Produtos em uma Plataforma de Venda de Seguros

**Nível:** INTERMEDIÁRIO  
**Temas:** Decomposição de monolito, domínios, bulkhead, single point of failure, plataforma interna, BFF com Server-Driven UI, isolamento de dados pessoais, integrações com parceiros

## Resumo do Problema

Uma empresa vende seguros pelo seu aplicativo: celular, residencial, auto, viagem, vida, pet e outros, somando **10 produtos**. Cada produto pode ser oferecido por **várias seguradoras parceiras**, cada uma com sua própria API de cotação, emissão e sinistro.

A arquitetura atual tem dois serviços: um **BFF** que monta as telas do app usando **Server-Driven UI** (o servidor define os componentes que o app exibe) e um **backend** que concentra todas as regras de negócio de todos os produtos. Ambos compartilham um banco de documentos. **Quatro times** mantêm os produtos na mesma base de código.

O sistema atende cerca de **50 mil requisições por minuto** com p99 de 150 ms. Os problemas:
- Uma falha pequena em um produto (por exemplo, a integração com uma seguradora de pet ficando lenta) já causou **indisponibilidade total** de todos os produtos.
- Os times se bloqueiam em deploys e conflitos de código.
- Dados pessoais de segurados de todos os produtos ficam no mesmo banco, com acesso amplo.

A empresa quer que cada produto seja um **domínio isolado**, mas sem perder as abstrações compartilhadas (cotação, checkout, emissão, telas) que tornam rápido lançar um produto novo.

## Requisitos Funcionais
- Cotação, contratação, emissão de apólice, pós-venda (endosso, cancelamento, sinistro) para cada produto.
- Integração com N seguradoras por produto.
- Telas do app definidas pelo servidor (Server-Driven UI).
- Lançar um novo produto reutilizando os fluxos comuns.

## Requisitos Não Funcionais
- **Isolamento de falhas**: um produto ou uma seguradora com problema não pode derrubar os demais.
- **Autonomia**: cada time faz deploy do seu produto de forma independente.
- **Isolamento de dados**: dados pessoais de cada produto acessíveis apenas pelo seu domínio.
- **Desempenho**: manter pelo menos o throughput atual (50 mil RPM) e p99 ≤ 150 ms.
- **Disponibilidade**: 99,95% por produto.

## Restrições
- Existe orçamento para separar o monolito, mas deseja-se o menor esforço possível.
- O app não pode exigir atualização na loja para que a mudança aconteça.
- As seguradoras parceiras têm SLAs e limites diferentes.

## Detalhes e Pistas de Implementação
- Antes de separar serviços, avalie aplicar **bulkheads** no monolito atual: pools de threads/conexões e timeouts por produto e por seguradora.
- Defina o que é **plataforma** (cotação genérica, checkout, pagamento, emissão, componentes de UI) e o que é **produto** (regras, integrações, telas específicas).
- Ofereça a plataforma como **bibliotecas/SDK**, **serviços compartilhados** ou **templates de serviço**. Quais os trade-offs de acoplamento de cada um?
- O BFF pode virar uma **composição** de telas: cada domínio de produto fornece a definição das suas telas.
- Separe os dados por produto (bancos ou coleções distintas, com credenciais distintas) e migre com **CDC**.
- Use **circuit breakers** por seguradora e degradação graciosa (ex.: esconder a seguradora indisponível da cotação).

## Extensões / Perguntas de Reflexão (Opcional)
- Um serviço por produto ou um serviço por **capacidade** (cotação, emissão, sinistro)? Qual reduz mais o raio de impacto?
- Como evitar que a "plataforma compartilhada" se torne um novo ponto único de falha?
- Como manter a experiência consistente no app com 4 times definindo telas?
- Como um cliente com 3 seguros diferentes vê tudo em uma única tela sem violar o isolamento de dados?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  APP[App Mobile] --> BFF[BFF / Composição de Telas SDUI]

  BFF --> PLAT[Serviços de Plataforma - checkout, pagamento, emissão]
  BFF --> D1[Domínio Seguro Celular]
  BFF --> D2[Domínio Seguro Residencial]
  BFF --> DN[Domínio Produto N]

  D1 --> DB1[(Dados Celular)]
  D2 --> DB2[(Dados Residencial)]
  DN --> DBN[(Dados Produto N)]

  D1 --> CB1{Circuit Breaker}
  CB1 --> S1[Seguradora A]
  CB1 --> S2[Seguradora B]
  D2 --> S3[Seguradora C]

  PLAT --> BUS[[Eventos]]
  D1 --> BUS
  D2 --> BUS
  DN --> BUS
```

## Desafio

Projetar a evolução para:

* 10 produtos / 4 times / 50 mil RPM
* 30 produtos / 12 times / 500 mil RPM
* Plataforma aberta para parceiros lançarem produtos próprios dentro do app
