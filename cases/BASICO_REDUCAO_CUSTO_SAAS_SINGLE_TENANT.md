# Redução de Custo em SaaS com uma Instância por Cliente

**Nível:** básico  
**Tema(s):** single-tenant vs. multi-tenant, autoscaling, scale to zero, agendamento de capacidade, densidade de recursos, isolamento, custo de nuvem  
**Resumo do problema:**  
Uma empresa vende um software web de **planejamento financeiro e forecast** para médias empresas. A aplicação é um monolito que roda em uma **máquina virtual dedicada por cliente**, cada uma conectada a um banco relacional gerenciado. São **180 clientes**, portanto 180 máquinas ligadas 24 horas por dia.

Uma análise de uso mostrou que **mais de 90% dos clientes só usam o sistema em horário comercial**, e que o uso intenso de CPU e memória acontece apenas em momentos específicos, como o fechamento mensal e a geração de forecasts. Fora disso, as máquinas ficam quase ociosas. A conta de nuvem cresce linearmente com cada cliente novo e já ameaça a margem do produto.

O objetivo é **reduzir o custo** sem piorar a experiência e mantendo o sistema disponível 24/7.

## Requisitos Funcionais
- Autenticação de usuários por cliente.
- Planejamento financeiro e geração de forecasts (processamento pesado sob demanda).
- O sistema deve continuar acessível fora do horário comercial (mesmo que com tempo de resposta inicial maior).
- Clientes não podem ver dados uns dos outros.

## Requisitos Não Funcionais
- **Custo**: reduzir a conta de infraestrutura em pelo menos 50%, sem ultrapassar o gasto atual em nenhum momento da transição.
- **Disponibilidade**: 24/7. Aceita-se um "cold start" de até 60 segundos fora do horário comercial.
- **Performance**: em horário comercial, tempo de resposta igual ao atual.
- **Isolamento**: o processamento pesado de um cliente não pode deixar os outros lentos.
- **Operação**: novos clientes devem ser provisionados em minutos, sem trabalho manual.

## Restrições
- A aplicação é um monolito e não pode ser reescrita agora.
- Cada cliente tem seu próprio banco; migrar para um banco compartilhado exige um projeto à parte.
- Alguns clientes grandes têm contrato que exige infraestrutura dedicada.

## Detalhes e Pistas de Implementação
- Compare as opções, da mais simples para a mais complexa:
  1. **Desligar/ligar por agenda** (horário comercial) e ligar sob demanda na primeira requisição.
  2. **Containerizar** e rodar vários clientes no mesmo cluster, com limites de CPU/memória por cliente (aumenta a densidade).
  3. **Multi-tenant de aplicação**: uma única frota atende todos os clientes, e o tenant é identificado na requisição.
- Separe o **processamento pesado** (forecast) em workers acionados por fila, que escalam conforme a demanda e podem usar instâncias mais baratas (spot/preemptíveis).
- Avalie também o custo dos **bancos**: é possível pausar ou reduzir bancos ociosos?
- Mantenha um **plano dedicado** para os clientes que exigem isolamento físico.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual a diferença de risco entre "várias aplicações no mesmo cluster" e "uma aplicação para todos os clientes"?
- Como cobrar de forma justa quando os recursos são compartilhados?
- O que acontece se todos os clientes fizerem o fechamento mensal no mesmo dia e hora?
- Como medir o custo por cliente depois que a infraestrutura deixar de ser dedicada?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Hoje
    C1[Cliente 1] --> VM1[VM dedicada 24/7] --> DB1[(Banco 1)]
    C2[Cliente 2] --> VM2[VM dedicada 24/7] --> DB2[(Banco 2)]
    CN[Cliente N] --> VMN[VM dedicada 24/7] --> DBN[(Banco N)]
  end

  subgraph Proposta
    U[Clientes] --> R[Roteador por Tenant]
    R --> POOL[Frota compartilhada com autoscaling]
    R --> DED[Instâncias dedicadas - contratos especiais]
    POOL --> Q[[Fila de Forecast]]
    Q --> WK[Workers sob demanda / spot]
    POOL --> DBS[(Bancos por cliente)]
    WK --> DBS
  end
```

## Desafio

Projetar a evolução para:

* 180 clientes
* 1.000 clientes
* 10.000 clientes (incluindo um plano gratuito com milhares de contas pouco usadas)
