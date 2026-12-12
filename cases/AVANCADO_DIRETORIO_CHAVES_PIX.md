## Título: Gestão de Chaves PIX Integrada ao Diretório Central (DICT)

**Nível:** AVANÇADO  
**Temas:** Consistência com sistema externo autoritativo, reconciliação, máquinas de estado de longa duração, agendamento persistente, idempotência, cache no caminho crítico, rate limiting imposto por terceiros, auditoria regulatória, LGPD

## Resumo do Problema

No PIX, uma **chave** (CPF/CNPJ, e-mail, telefone ou chave aleatória) aponta para uma conta em uma instituição. O registro oficial de todas as chaves é um **diretório centralizado operado pelo Banco Central** (o DICT). Cada instituição participante mantém seu próprio repositório local de chaves e precisa mantê-lo **fiel ao estado do diretório central**.

Uma instituição financeira com **15 milhões de clientes** e **25 milhões de chaves** precisa implantar esse serviço, cobrindo o ciclo de vida completo:
- **Cadastro** de chaves (validando unicidade global no diretório).
- **Portabilidade**: o cliente leva a chave para outra instituição (ou traz de outra).
- **Reivindicação de posse**: alguém reivindica uma chave (ex.: telefone) que está vinculada a outra pessoa; o titular atual tem **7 dias** para responder, e após esse prazo a reivindicação é aprovada automaticamente.
- **Exclusão** e atualização de dados.
- **Consulta** de chaves no momento de iniciar um pagamento (caminho crítico do PIX).

O diretório central envia notificações assíncronas de mudanças, mas notificações podem ser perdidas. Por isso existe um processo de **verificação de sincronização** periódica que compara o inventário local com o central e corrige divergências.

## Requisitos Funcionais
- Cadastrar chaves dos tipos permitidos, validando unicidade no diretório central antes de confirmar.
- Fluxos de **portabilidade** e **reivindicação** com todos os desfechos: confirmação pelo doador, cancelamento pelo titular e aprovação automática por expiração de prazo.
- Consultar chaves para iniciação de pagamentos, com **mascaramento** de dados pessoais conforme norma.
- Processar notificações assíncronas do diretório de forma **idempotente** e sem perda.
- Executar a **verificação de sincronização** periodicamente, classificar divergências e corrigir ou escalar para revisão manual.
- Registrar trilha de auditoria completa de cada evento do ciclo de vida da chave.
- Detectar comportamento anômalo (ex.: muitas reivindicações de chaves de terceiros por um mesmo cliente).

## Requisitos Não Funcionais
- **Latência**: consulta de chave p99 < 50 ms (está no caminho crítico do pagamento).
- **Disponibilidade**: a consulta não pode parar quando o diretório central estiver indisponível ou em manutenção.
- **Consistência**: eventual com o diretório, mas com divergência **limitada e verificável**; divergências silenciosas são inaceitáveis.
- **Idempotência**: todas as mutações, inclusive jobs de expiração e de sincronização, devem tolerar execução duplicada.
- **Prazos**: controlados por agendador **persistente**, não por timers em memória.
- **Volume**: 3 mil consultas/segundo no pico; dezenas de milhares de operações de cadastro e portabilidade por dia.
- **Auditoria**: rastrear quem solicitou, qual sistema processou, qual resposta o diretório retornou e quando.

## Restrições
- As APIs do diretório central são definidas unilateralmente pelo regulador, incluindo mudanças de versão.
- O regulador impõe **limites de requisições** por participante para escrita e para sincronização.
- O prazo de 7 dias da reivindicação é regulatório e não configurável.
- A instituição **não pode** atrasar ou dificultar a portabilidade como forma de reter o cliente.
- Unicidade é global: tentativa de duplicata é **erro definitivo**, não deve ser retentada.
- Logs de auditoria contêm dados pessoais e precisam seguir a LGPD (criptografia, acesso por papel, retenção definida).

## Detalhes e Pistas de Implementação
- Modele cada chave e cada reivindicação como **máquinas de estado** persistidas, com transições auditadas.
- Classifique erros do diretório em **transitórios** (retentar com backoff) e **definitivos** (encerrar e notificar o cliente).
- Use **cache local** para consultas com invalidação por evento (notificação ou mudança local) e política explícita para quando o diretório estiver fora.
- A sincronização pode usar **cursor/delta** e **hashes por faixa** de chaves para comparar sem baixar tudo, respeitando o rate limit.
- O agendador de prazos (expiração de reivindicação) deve ser **persistente e idempotente**, por exemplo com tabela de prazos + lease.
- Use **outbox** para garantir que mudanças locais e notificações ao cliente aconteçam juntas.
- Separe o **caminho de consulta** (alta disponibilidade, leitura) do **caminho de mutação** (consistência, integração com o diretório).

## Extensões / Perguntas de Reflexão (Opcional)
- O que fazer quando a sincronização encontra uma chave que existe no diretório como sua, mas não existe localmente?
- Como implantar uma nova versão obrigatória da API do diretório com prazo curto?
- Como lidar com uma reivindicação aberta enquanto o cliente também solicita portabilidade da mesma chave?
- Qual o impacto de um cache desatualizado em uma consulta de chave durante um golpe?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  APP[App do Cliente] --> API[API de Chaves]
  PAY[Iniciação de Pagamento] --> QRY[Serviço de Consulta]
  QRY --> CACHE[(Cache de Chaves)]
  CACHE -- miss --> KDB

  API --> SM[Máquinas de Estado - chave / reivindicação]
  SM --> KDB[(Repositório Local de Chaves)]
  SM --> DICT[Diretório Central - DICT]
  SM -- outbox --> BUS[[Eventos]]
  BUS --> NOT[Notificações ao Cliente]
  BUS -. invalida .-> CACHE

  DICT -- notificações assíncronas --> INB[Consumidor de Notificações - idempotente]
  INB --> SM

  SCH[Agendador Persistente de Prazos] --> SM
  VS[Verificação de Sincronização - rate limited] --> DICT
  VS --> KDB
  VS -- divergência --> REV[Revisão Manual]

  SM --> AUD[(Trilha de Auditoria - criptografada)]
```

## Desafio

Escalar o sistema para:

* 25 milhões de chaves / 3 mil consultas por segundo
* 100 milhões de chaves / 20 mil consultas por segundo
* Oferecer o serviço como plataforma para instituições menores (multi-participante)
