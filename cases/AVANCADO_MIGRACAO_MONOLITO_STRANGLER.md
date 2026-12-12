## Título: Decomposição de Monolito de E-commerce com Strangler Fig e Migração de Dados Online

**Nível:** AVANÇADO  
**Temas:** Monolitos e microsserviços, domain-driven design, strangler fig, anti-corruption layer, change data capture (CDC), dual write, outbox, estratégias de deploy, feature flags, consistência eventual, observabilidade

## Resumo do Problema

Um varejista com **15 anos de operação online** tem um e-commerce construído como um **monolito** em uma única aplicação com um único banco relacional de **4 TB** e mais de **900 tabelas**. A plataforma fatura R$ 3 bilhões por ano e atende **2 milhões de pedidos/mês**.

O monolito concentra catálogo, preços, promoções, carrinho, checkout, pedidos, estoque, logística, marketplace de sellers e programa de fidelidade. Problemas atuais:
- **120 desenvolvedores** em 14 squads trabalhando no mesmo repositório; o deploy acontece uma vez por semana, com janela de manutenção, e falha em 1 de cada 4 tentativas.
- Uma promoção mal configurada no módulo de preços já derrubou o **checkout inteiro**.
- O banco não escala verticalmente mais; consultas de relatórios disputam recursos com pedidos.
- Há tabelas compartilhadas por vários módulos (ex.: `produtos` é lida e escrita por catálogo, estoque, preço e marketplace).

A empresa decidiu migrar para uma arquitetura de serviços ao longo de **24 meses**, sem **big bang**, sem congelar o desenvolvimento de novas funcionalidades e **sem janela de indisponibilidade** em datas comerciais (Black Friday, Natal, Dia das Mães).

## Requisitos Funcionais
- Identificar os **bounded contexts** e definir a ordem de extração dos domínios.
- Extrair domínios do monolito progressivamente, redirecionando tráfego aos poucos (por rota, por percentual de usuários, por seller).
- Manter **dados sincronizados** entre o monolito e os novos serviços durante o período de transição, nos dois sentidos quando necessário.
- Permitir **rollback** de qualquer etapa de migração em minutos.
- Garantir que relatórios financeiros e fiscais continuem corretos durante toda a migração.
- Desativar (descomissionar) as partes do monolito e as tabelas que deixarem de ser usadas.

## Requisitos Não Funcionais
- **Disponibilidade**: 99,95% durante toda a migração; nenhuma janela de manutenção planejada.
- **Consistência**: divergência entre dados no monolito e nos novos serviços deve ser **detectada e reconciliada** automaticamente; atraso máximo de sincronização de 5 segundos.
- **Performance**: a latência do checkout não pode piorar mais de 10% durante a transição.
- **Autonomia**: ao final, cada squad deve conseguir fazer deploy do seu domínio **várias vezes ao dia**, de forma independente.
- **Observabilidade**: tracing distribuído que atravesse o monolito e os novos serviços; métricas de comparação entre implementações antiga e nova.
- **Segurança**: autenticação e autorização unificadas entre monolito e serviços.

## Restrições
- O monolito continua recebendo funcionalidades novas durante a migração (o negócio não para).
- Existem **procedures** e **triggers** no banco com regras de negócio críticas e pouco documentadas.
- Integrações com ERP e transportadoras acessam o banco do monolito **diretamente**.
- O time de infraestrutura exige que os novos serviços rodem em Kubernetes, enquanto o monolito permanece em VMs.

## Detalhes e Pistas de Implementação
- Use um **proxy/API gateway** na frente do monolito como ponto de desvio do tráfego (**strangler fig**): rotas migradas vão para o novo serviço, o restante continua no monolito.
- Comece por domínios com **baixo acoplamento** e **alto valor** (ex.: catálogo de leitura, busca, notificações) antes de atacar o núcleo transacional (pedidos e pagamentos).
- Para sincronizar dados, prefira **CDC** (captura de mudanças a partir do log do banco) ao **dual write** direto na aplicação. Por quê?
- Use uma **anti-corruption layer** para que os novos serviços não herdem o modelo de dados legado.
- Aplique **shadow traffic** e **comparação de respostas** (dark launch): o novo serviço processa a requisição em paralelo e os resultados são comparados, sem impactar o usuário.
- Controle o desvio de tráfego com **feature flags** e **canary releases** por percentual, região ou seller.
- Defina claramente quem é o **dono da escrita** de cada dado em cada fase (monolito, novo serviço ou ambos), evitando dois "donos" ao mesmo tempo.
- Construa um **job de reconciliação** que compare monolito e novos serviços e gere alertas de divergência.
- Ofereça às integrações externas uma **API ou eventos** estáveis antes de mudar o banco que elas acessam.

## Extensões / Perguntas de Reflexão (Opcional)
- Como decidir se um domínio deve virar **um** serviço ou **vários**? Qual o risco de criar um "monolito distribuído"?
- O que fazer quando uma transação do monolito envolve tabelas de três domínios diferentes? Saga, eventos ou manter junto por enquanto?
- Como migrar regras de negócio escondidas em **triggers** sem quebrar comportamentos que ninguém conhece?
- Como medir se a migração está gerando valor (lead time, frequência de deploy, taxa de falha, MTTR)?
- Em que momento vale parar a migração e manter parte do sistema como um **monolito modular**?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Clientes / Apps] --> GW[API Gateway / Strangler Proxy + Feature Flags]

  GW -- rotas legadas --> MONO[Monolito E-commerce - VMs]
  GW -- rotas migradas / canary --> NEW

  MONO --> LDB[(Banco Legado 4 TB)]

  subgraph NEW[Novos Serviços - Kubernetes]
    CAT[Catálogo] --> CDB[(DB Catálogo)]
    PRC[Preços e Promoções] --> PDB[(DB Preços)]
    ORD[Pedidos] --> ODB[(DB Pedidos)]
  end

  ACL[Anti-Corruption Layer]
  LDB -- CDC --> BUS[[Stream de Mudanças / Eventos]]
  BUS --> ACL --> CAT
  ACL --> PRC
  ORD -- outbox / eventos --> BUS
  BUS -- sync reverso temporário --> MONO

  REC[Job de Reconciliação] --> LDB
  REC --> CDB
  REC --> PDB

  GW -. shadow traffic .-> NEW
  ERP[ERP / Transportadoras] -- antes: acesso direto --> LDB
  ERP -- depois: API/eventos --> BUS
```

## Desafio

Planejar a migração em fases:

* Fase 1 (0–6 meses): extração de domínios de leitura e preparação da infraestrutura de migração
* Fase 2 (6–18 meses): extração do núcleo transacional (carrinho, checkout, pedidos, estoque)
* Fase 3 (18–24 meses): descomissionamento do monolito e do banco legado, incluindo uma Black Friday no meio da migração
