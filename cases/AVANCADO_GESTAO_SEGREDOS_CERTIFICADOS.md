## Título: Plataforma Corporativa de Gestão de Segredos e Certificados Digitais

**Nível:** AVANÇADO  
**Temas:** Gestão de segredos, PKI interna, identidade de workloads, credenciais dinâmicas, rotação automática, alta disponibilidade multi-zona, disaster recovery, single point of failure, cache e resiliência dos consumidores, auditoria

## Resumo do Problema

Uma organização de grande porte possui um ambiente heterogêneo: aplicações monolíticas em máquinas virtuais, microsserviços em clusters de containers, servidores web e pipelines de CI/CD. Todas dependem de informações sensíveis: senhas de bancos de dados, tokens de APIs externas, chaves de criptografia e **certificados TLS**.

Hoje esses segredos estão espalhados em arquivos de configuração, variáveis de ambiente, ferramentas diferentes por time e até em planilhas. Isso torna o controle de acesso e a auditoria praticamente impossíveis. A rotação de credenciais é manual e rara, e no último ano ocorreram **dois incidentes** por certificados expirados em produção e um vazamento de senha de banco em um repositório de código.

São **700 aplicações** e **1.500 certificados internos**, com expectativa de **dobrar** em dois anos. O objetivo é projetar uma plataforma corporativa que centralize a governança e automatize a gestão de segredos, credenciais e certificados.

O ponto crítico: essa plataforma se torna uma **dependência de todas as aplicações**. Se ela cair, novas instâncias não sobem, credenciais expiram e certificados não renovam. Ela não pode virar o maior ponto único de falha da empresa.

## Requisitos Funcionais
- Gerenciamento centralizado de segredos, credenciais e certificados.
- Autenticação de aplicações em containers, máquinas virtuais e pipelines de CI/CD **sem segredos compartilhados** (identidade de workload).
- Armazenar, consultar, atualizar, **rotacionar** e **revogar** segredos.
- Emissão, distribuição, renovação e revogação automáticas de **certificados internos**.
- **Credenciais dinâmicas e temporárias** para bancos de dados e serviços compatíveis.
- Isolamento de permissões entre aplicações, times e ambientes (dev, homologação, produção).
- **Auditoria** de toda operação com informação sensível.
- Aplicações recebem novas credenciais **sem intervenção manual** e sem reinício quando possível.

## Requisitos Não Funcionais
- **Disponibilidade**: 99,95% mensal; tolerância à falha de uma zona de disponibilidade inteira.
- **Escalabilidade**: de 700 para 1.400 aplicações, com picos de 500 requisições/segundo (ex.: deploy em massa, reinício de cluster).
- **Desempenho**: p95 < 300 ms para autenticação e leitura simples de segredo.
- **Resiliência dos consumidores**: aplicações em execução continuam funcionando durante uma indisponibilidade temporária da plataforma.
- **Disaster recovery**: RPO ≤ 15 minutos e RTO ≤ 60 minutos.
- **Segurança**: criptografia em trânsito e repouso, menor privilégio, proteção da chave mestra.
- **Manutenibilidade**: upgrades da plataforma sem impacto para os consumidores.
- **Observabilidade**: métricas, logs e alertas de disponibilidade, latência, falhas de autenticação e certificados próximos do vencimento.

## Restrições
- Compatível com containers, máquinas virtuais e CI/CD.
- Segredos não podem ficar em repositórios de código ou imagens de container.
- Proibido distribuir credenciais administrativas compartilhadas para as aplicações.
- Segregação entre ambientes.
- Uso de múltiplas zonas de disponibilidade.
- Pode usar open source, serviços gerenciados ou ferramentas comerciais, considerando custo de licença e operação.

## Detalhes e Pistas de Implementação
- Resolva o problema do **"segredo zero"**: como a aplicação se autentica sem já ter um segredo? (identidade nativa da plataforma de containers, identidade da máquina, tokens OIDC do CI/CD).
- Compare uma **plataforma centralizada única** vs. **ferramentas integradas** (cofre de segredos + PKI + gerenciador de certificados no cluster).
- Para resiliência, use **agentes/sidecars** que mantêm um **cache local** de segredos e renovam antes de expirar (lease com margem).
- Credenciais dinâmicas com **TTL curto** reduzem o impacto de vazamentos, mas aumentam a dependência da plataforma. Como equilibrar?
- Use **hierarquia de PKI** (CA raiz offline, CAs intermediárias online) e certificados de curta duração com renovação automática.
- Proteja a chave mestra com **HSM/KMS** e defina o processo de abertura (unseal) após um desastre.
- Replicação entre zonas (cluster com consenso) e **réplicas de leitura** em outra região para DR.
- **Tiering** de aplicações: as críticas recebem mais cache e margem de renovação.

## Extensões / Perguntas de Reflexão (Opcional)
- Se a plataforma ficar 2 horas fora, o que para primeiro? Como você ordenaria a recuperação?
- Como migrar 700 aplicações para a plataforma sem um "big bang"?
- Como revogar em massa todas as credenciais de um time após um incidente de segurança?
- Como lidar com aplicações legadas que só conseguem ler segredos de um arquivo e não sabem renovar?
- Qual o impacto de um certificado raiz comprometido e como você se prepararia para trocá-lo?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Consumidores
    K8S[Pods em Containers + Sidecar/Cache]
    VM[VMs + Agente/Cache]
    CI[Pipelines CI/CD - token OIDC]
  end

  subgraph Plataforma - multi-zona
    AUTH[Autenticação de Workloads]
    SEC[Cofre de Segredos - cluster com consenso]
    DYN[Credenciais Dinâmicas]
    PKI[PKI - CAs Intermediárias]
    AUD[(Auditoria)]
  end

  ROOT[CA Raiz Offline] -.-> PKI
  HSM[HSM / KMS - chave mestra] -.-> SEC

  K8S --> AUTH
  VM --> AUTH
  CI --> AUTH
  AUTH --> SEC
  SEC --> DYN --> DBS[(Bancos de Dados)]
  K8S --> PKI
  VM --> PKI
  SEC --> AUD
  PKI --> AUD

  SEC -- replicação --> DR[Réplica em Região de DR]
  SEC -.-> OBS[Alertas: falhas, latência, certificados a vencer]
```

## Desafio

Escalar o sistema para:

* 700 aplicações / 1.500 certificados
* 1.400 aplicações / 10 mil certificados de curta duração
* 10 mil workloads em múltiplas nuvens e data centers com identidade unificada (zero trust entre serviços)
