## Título: Backend de Crédito Compartilhado entre Instituições do Mesmo Grupo

**Nível:** INTERMEDIÁRIO  
**Temas:** Multi-tenancy, isolamento de dados, compliance, estratégias de regras por tenant, identidade e autorização, observabilidade segregada, evolução para separação física

## Resumo do Problema

Um grupo financeiro possui **duas instituições** (por exemplo, um banco de varejo e uma financeira) que oferecem crédito pessoal. Cada uma tem seu próprio aplicativo e site, mas hoje elas também têm **backends de crédito separados**, com muito código duplicado e times diferentes resolvendo os mesmos problemas.

O grupo decidiu **unificar o backend de crédito** (análise, simulação e contratação), mantendo os front-ends independentes. Porém, por exigência regulatória, as instituições **não podem acessar os dados uma da outra, nem por acidente**. Cada uma também tem suas próprias regras de crédito, taxas e políticas de risco, e a área jurídica exige que a solução permita **separar completamente** os sistemas no futuro, caso uma das instituições seja vendida.

Na primeira versão, a instituição é identificada por um header na requisição. O time de segurança já apontou que isso não é suficiente.

## Requisitos Funcionais
- Identificar a instituição (tenant) de forma segura em cada requisição.
- **Análise de crédito** com regras, políticas e modelos específicos por instituição.
- **Simulação** (prazo, taxa, valor da parcela, CET).
- **Contratação**: persistir propostas e contratos.
- **Auditoria** completa das decisões de crédito, por instituição.
- Permitir que uma nova instituição do grupo seja incluída no futuro.

## Requisitos Não Funcionais
- **Isolamento total** de dados entre instituições (banco, cache, filas, logs, backups).
- **Latência**: média < 200 ms para simulação e consulta de propostas.
- **Disponibilidade**: 99,9%; um problema causado por uma instituição (ex.: pico de campanha) não pode derrubar a outra.
- **Escalabilidade**: picos de 10x em campanhas de crédito.
- **Rastreabilidade**: logs e métricas segregados por instituição, com acesso restrito a cada time de compliance.
- **Separabilidade**: deve ser possível migrar uma instituição para infraestrutura própria em semanas, não em meses.

## Restrições
- O backend deve ser compartilhado (código e, preferencialmente, infraestrutura).
- O header de identificação não pode ser o único mecanismo de segurança.
- Os dados de uma instituição não podem ser acessados pela outra, nem por consultas internas de suporte.

## Detalhes e Pistas de Implementação
- Derive o tenant de uma **credencial assinada** (token emitido pelo provedor de identidade de cada instituição), e não de um header livre.
- Compare os modelos de isolamento de dados: **coluna de tenant**, **schema por tenant** e **banco/instância por tenant**. Qual atende à exigência de separabilidade?
- Propague o contexto do tenant até a camada de dados e **falhe fechado**: sem tenant, sem acesso.
- Use o **Strategy Pattern** (ou um motor de regras configurável) para as políticas de crédito de cada instituição.
- Separe filas, tópicos, chaves de cache e chaves de criptografia por tenant.
- Considere **bulkheads** por instituição (pools de conexões, réplicas ou até células separadas).
- Escreva **testes automatizados de isolamento** que tentam acessar dados de outro tenant.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual o custo e a complexidade de cada modelo de isolamento quando entrar uma terceira e uma quarta instituição?
- Como um time de suporte do grupo investiga um incidente sem violar o isolamento?
- Como lidar com um cliente que tem relacionamento com as duas instituições?
- Até que ponto faz sentido compartilhar o código antes que as regras específicas virem uma série de `if (instituicao == ...)`?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  FA[Front-end Instituição A] --> GW[API Gateway]
  FB[Front-end Instituição B] --> GW
  GW <--> IDP[Provedores de Identidade - token com tenant]

  GW --> CR[Serviço de Crédito Compartilhado]
  CR --> CTX[Contexto de Tenant]
  CTX --> RA[Regras/Políticas A]
  CTX --> RB[Regras/Políticas B]

  CR --> DBA[(Dados Instituição A)]
  CR --> DBB[(Dados Instituição B)]
  CR --> QA[[Eventos A]]
  CR --> QB[[Eventos B]]

  CR -. logs/métricas A .-> OBSA[Observabilidade A]
  CR -. logs/métricas B .-> OBSB[Observabilidade B]
```

## Desafio

Projetar a evolução para:

* 2 instituições / 1 milhão de simulações por dia
* 5 instituições / 10 milhões de simulações por dia
* Separação completa de uma instituição vendida para outro grupo, sem downtime para a outra
