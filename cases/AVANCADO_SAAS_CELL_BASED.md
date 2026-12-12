## Título: Migração de SaaS Multi-Tenant para Arquitetura Baseada em Células

**Nível:** AVANÇADO  
**Temas:** Cell-based architecture, multi-tenancy, noisy neighbor, blast radius, roteamento de tenants, sharding, migração de dados online, estratégias de deploy, control plane vs. data plane

## Resumo do Problema

Uma empresa oferece um **ERP em nuvem** para pequenas e médias empresas: emissão de notas fiscais, financeiro, estoque e folha de pagamento. São **35 mil empresas clientes** (tenants) e cerca de **400 mil usuários**. Toda a plataforma roda em um único conjunto de serviços compartilhados, com **um único cluster de banco de dados** particionado logicamente por `tenant_id`.

Nos últimos 12 meses ocorreram três incidentes graves:
1. Um cliente grande importou 8 milhões de notas fiscais de uma vez, saturou o banco e deixou **todos os clientes** sem emitir notas por 2 horas.
2. Um deploy com bug em uma migração de schema afetou **100% dos clientes** simultaneamente.
3. Uma falha na zona de disponibilidade onde estava o banco primário derrubou a plataforma inteira por 47 minutos no dia de fechamento da folha de pagamento.

A diretoria definiu uma meta: **nenhum incidente pode afetar mais de 5% dos clientes**. O time de arquitetura propôs migrar para uma **arquitetura baseada em células**, onde cada célula é uma cópia completa e independente da stack, atendendo a um subconjunto de tenants.

## Requisitos Funcionais
- Cada tenant pertence a exatamente **uma célula** em um dado momento.
- Um **roteador** (cell router) direciona cada requisição para a célula correta com base no tenant (subdomínio, token ou header).
- Permitir **mover um tenant** de uma célula para outra (rebalanceamento) com downtime máximo de **1 minuto** para aquele tenant.
- Clientes **enterprise** podem ter uma célula dedicada.
- Novos tenants são alocados automaticamente na célula com menor ocupação.
- Funcionalidades que dependem de dados de **todos os tenants** (ex.: painel interno de faturamento, relatórios de uso) continuam funcionando.

## Requisitos Não Funcionais
- **Blast radius**: falhas de infraestrutura, deploy ou carga devem impactar no máximo **5% dos tenants**.
- **Disponibilidade**: 99,95% por célula; o roteador e o control plane com 99,99%.
- **Latência adicional** do roteamento: p99 < 10 ms.
- **Deploy**: novas versões entram por **ondas** de células (canary → 10% → 50% → 100%), com rollback automático.
- **Isolamento**: uma célula não pode depender, em tempo de execução, de outra célula.
- **Custo**: o overhead de infraestrutura fixa por célula deve ser conhecido e justificado.
- **Observabilidade**: métricas por célula e por tenant, com visão agregada da frota.

## Restrições
- A migração precisa acontecer **sem parar o produto**, ao longo de vários meses.
- Algumas integrações externas (prefeituras, Receita Federal) usam lista de IPs liberados.
- O código atual tem consultas que fazem `JOIN` entre dados de tenants diferentes em relatórios internos.

## Detalhes e Pistas de Implementação
- Separe claramente o **control plane** (cadastro de tenants, mapeamento tenant → célula, provisionamento de células) do **data plane** (as células servindo tráfego).
- O roteador deve ser o componente **mais simples e mais confiável** do sistema: mapeamento em cache local, atualizado de forma assíncrona, capaz de operar se o control plane cair.
- Defina o **tamanho da célula** por um limite máximo testado (tenants, requisições, volume de dados), não por "quanto couber".
- A migração de um tenant entre células pode seguir: cópia em background → replicação de mudanças (CDC) → bloqueio de escrita → virada do roteamento → liberação.
- Dados globais (catálogo de planos, autenticação) precisam de uma estratégia: replicação para cada célula ou serviço global separado. Qual o impacto de cada um no blast radius?
- Relatórios cross-tenant devem ser movidos para um **data warehouse** alimentado de forma assíncrona por todas as células.
- Use **shuffle sharding** ou células dedicadas para isolar tenants muito grandes.

## Extensões / Perguntas de Reflexão (Opcional)
- O roteador não seria um novo **single point of failure**? Como reduzir esse risco?
- Qual a diferença entre cell-based architecture e simplesmente fazer sharding do banco?
- Como priorizar quais tenants migrar primeiro para as novas células?
- Como lidar com um bug que só aparece na célula 7, mas o deploy já chegou à onda de 50%?
- Como evoluir para células em **múltiplas regiões** para atender clientes fora do Brasil, respeitando residência de dados?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart TB
  U[Usuários dos Tenants] --> EDGE[DNS / CDN / WAF]
  EDGE --> ROUTER[Cell Router - mapa tenant→célula em cache local]

  subgraph ControlPlane[Control Plane]
    REG[(Registro de Tenants e Células)]
    PROV[Provisionador de Células]
    MIG[Orquestrador de Migração de Tenants]
    DEP[Orquestrador de Deploy em Ondas]
  end

  REG -. sync assíncrono .-> ROUTER

  subgraph C1[Célula 1]
    A1[Serviços ERP] --> D1[(Banco Célula 1)]
  end
  subgraph C2[Célula 2]
    A2[Serviços ERP] --> D2[(Banco Célula 2)]
  end
  subgraph CN[Célula N - Enterprise Dedicada]
    AN[Serviços ERP] --> DN[(Banco Célula N)]
  end

  ROUTER --> C1
  ROUTER --> C2
  ROUTER --> CN

  PROV --> C1
  PROV --> C2
  PROV --> CN
  MIG -- CDC / cópia --> D1
  MIG -- CDC / cópia --> D2
  DEP --> C1
  DEP --> C2
  DEP --> CN

  D1 -. eventos assíncronos .-> DW[(Data Warehouse Global)]
  D2 -.-> DW
  DN -.-> DW
```

## Desafio

Projetar a evolução para:

* 35 mil tenants em ~20 células em uma região
* 350 mil tenants em ~200 células em duas regiões
* 3,5 milhões de tenants em múltiplas regiões, com residência de dados por país
