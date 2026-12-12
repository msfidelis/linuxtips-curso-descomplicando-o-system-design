## Título: ERP Multi-Filial com Operação Offline e Sincronização Central

**Nível:** INTERMEDIÁRIO  
**Temas:** Offline-first, sincronização bidirecional, resolução de conflitos, replicação, multi-tenancy sem banco por cliente, filas locais, idempotência, consolidação de dados

## Resumo do Problema

Uma empresa desenvolve um ERP para **distribuidoras regionais de combustível e lubrificantes**. Cada cliente (distribuidora) tem várias **filiais** e uma frota de **motoristas** que fazem entregas e emitem notas fiscais no momento da entrega, usando um app no celular e uma impressora portátil.

A operação tem duas características difíceis:
- Filiais e caminhões frequentemente ficam **sem internet** (zonas rurais, estradas), mas a operação não pode parar: é preciso emitir notas em **contingência**, registrar entregas, consultar rotas e movimentar estoque.
- A matriz precisa de uma **visão consolidada** (financeiro, estoque, vendas) de todas as filiais.

Hoje cada filial roda o sistema com seu **próprio banco de dados local**, e os dados são copiados para a matriz por jobs noturnos e chamadas de API ad-hoc. O resultado é inconsistência, retrabalho e relatórios que só ficam corretos no dia seguinte. Ao mesmo tempo, a empresa quer transformar o ERP em **SaaS**, atendendo **60 clientes** no início, **sem uma instância de banco por cliente** e com orçamento de infraestrutura bem limitado.

## Requisitos Funcionais
- Módulos de financeiro, comercial, estoque, logística e manutenção de frota.
- App do motorista com rota, registro de entrega e emissão de nota fiscal, funcionando **offline**.
- Emissão de nota em **contingência** quando a autoridade fiscal estiver inacessível, com transmissão posterior.
- Sincronização automática dos dados locais com a nuvem quando a conexão voltar.
- Visão consolidada para a matriz e gestores.
- Movimentação de estoque entre filiais.

## Requisitos Não Funcionais
- **Disponibilidade local**: filiais e motoristas operam 100% do tempo, com ou sem internet.
- **Consistência**: após a reconexão, dados sincronizados em até 5 minutos; nenhum registro perdido ou duplicado.
- **Conflitos**: regras determinísticas e auditáveis para resolver edições concorrentes.
- **Multi-tenancy**: clientes isolados logicamente sem banco dedicado por cliente.
- **Custo**: infraestrutura de nuvem até um teto fixo mensal durante o MVP (até 10 clientes).
- **Segurança**: dados locais criptografados; dispositivo perdido pode ser revogado remotamente.

## Restrições
- O ERP atual é um monolito legado usado por toda a operação; a migração precisa ser gradual.
- Notas fiscais têm numeração sequencial controlada e regras fiscais de contingência.
- Conectividade das filiais e caminhões é imprevisível (de minutos a dias offline).

## Detalhes e Pistas de Implementação
- Classifique os dados por **dono e padrão de escrita**: o que só a filial escreve (vendas locais), o que só a matriz escreve (cadastro de produtos, preços) e o que ambos podem alterar (estoque compartilhado, cadastro de clientes).
- Use uma **fila local (outbox)** em cada dispositivo/filial: toda operação vira um evento com ID único, enviado quando houver conexão.
- Para dados com conflito, compare **last-write-wins**, **regras de negócio por campo** e **CRDTs** (ex.: contadores de estoque como soma de movimentações em vez de saldo absoluto).
- Modele estoque como **movimentações** (eventos), não como saldo, para que a sincronização seja uma soma, não uma sobrescrita.
- Reserve **faixas de numeração** de notas por dispositivo para emissão offline sem colisão.
- Na nuvem, use banco compartilhado com **tenant_id** e isolamento por linha (ou schema por cliente) para caber no orçamento.

## Extensões / Perguntas de Reflexão (Opcional)
- Dois vendedores offline vendem o último item do estoque para clientes diferentes. Quem fica com o item?
- Como migrar uma filial do modelo antigo (banco local completo) para o novo sem parar a operação?
- Qual o impacto do teorema CAP neste cenário? Onde o sistema escolhe disponibilidade e onde escolhe consistência?
- Como evitar que um dispositivo que ficou 2 semanas offline sobrescreva dados mais novos?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Campo
    APP[App do Motorista - banco local + outbox] --> PRN[Impressora Portátil]
  end

  subgraph Filial
    LOC[ERP da Filial - banco local + outbox]
  end

  subgraph Nuvem
    SYNC[Serviço de Sincronização]
    CONF[Resolução de Conflitos]
    ERP[ERP Central Multi-tenant]
    DB[(Banco Compartilhado - tenant_id)]
    FIS[Transmissão Fiscal / Contingência]
    BI[Visão Consolidada]
  end

  APP -- eventos quando online --> SYNC
  LOC -- eventos quando online --> SYNC
  SYNC --> CONF --> DB
  ERP --> DB
  SYNC -- dados mestres e rotas --> APP
  SYNC -- dados mestres --> LOC
  DB --> FIS --> AUT[Autoridade Fiscal]
  DB --> BI
```

## Desafio

Escalar o sistema para:

* 10 clientes / 50 filiais / 200 motoristas
* 60 clientes / 400 filiais / 2.000 motoristas
* 1.000 clientes em outros segmentos com operação offline (agronegócio, distribuição de bebidas)
