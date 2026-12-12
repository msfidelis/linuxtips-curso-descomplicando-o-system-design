## Título: Plataforma de Geração de Vídeos Personalizados com IA a partir de Templates

**Nível:** AVANÇADO  
**Temas:** Pipelines multi-etapa, workflows com checkpoint, filas separadas por perfil de carga, GPU e custo, rate limiting de provedor externo, isolamento entre clientes (fair scheduling), cotas, idempotência, notificações em tempo real

## Resumo do Problema

Uma plataforma permite que pessoas sem conhecimento de edição criem **vídeos curtos (15 a 90 segundos)** a partir de **templates**. Cada template define cenas, transições, trilha sonora, áreas de texto e espaços para mídia. O usuário escolhe um template, envia seus materiais (logotipo, imagens, trechos de vídeo) e descreve em linguagem natural o objetivo do vídeo.

Um pipeline assíncrono então:
1. Chama um **provedor externo de IA generativa** para criar roteiro, textos e narração.
2. Normaliza os vídeos enviados.
3. **Renderiza** as cenas (etapa intensiva em CPU/GPU, que leva minutos).
4. Codifica o resultado em vários formatos (vertical, horizontal, quadrado) e entrega via CDN.
5. Notifica o usuário.

A implementação atual é simples: uma API registra o job numa fila consumida por um único pool de workers, e o front-end faz polling do status. Com o crescimento, surgiram problemas:
- Tarefas leves e pesadas disputam os mesmos workers.
- Uma falha na renderização obriga a **repetir chamadas caras** à IA.
- O **limite de requisições** do provedor de IA gera falhas em cascata.
- Clientes com alto volume **atrasam os demais**.
- O polling sobrecarrega a API.

## Requisitos Funcionais
- Cadastro, autenticação e perfis de usuário e administrador.
- Catálogo de **templates versionados** (alterar um template não afeta vídeos em produção).
- Envio de materiais e de um briefing em texto.
- Geração por IA de roteiro, textos por cena e narração, com **revisão e edição** pelo usuário antes da renderização.
- Renderização em múltiplos formatos com miniaturas.
- Acompanhamento do progresso por etapa.
- **Reprocessamento a partir da etapa que falhou**, sem refazer as anteriores.
- Notificação quando o vídeo fica pronto ou falha.
- Histórico, download e compartilhamento por link temporário.
- **Cotas** de geração por plano e painel de uso.
- **Moderação** do conteúdo gerado antes da entrega.

## Requisitos Não Funcionais
- **Desempenho**: criação de job < 200 ms; ponta a ponta p95 < 10 minutos para um vídeo de 30 s.
- **Disponibilidade**: API com 99,9%.
- **Durabilidade**: nenhum job aceito é perdido, mesmo com falha de workers.
- **Idempotência**: retentativas não duplicam vídeos, notificações ou consumo de cota.
- **Escalabilidade**: picos de 10x o volume médio, com workers escalando pela profundidade das filas.
- **Isolamento**: um cliente com alto volume não degrada os demais.
- **Resiliência**: falhas ou lentidão do provedor de IA degradam de forma controlada.
- **Custo**: custo de processamento e IA por vídeo abaixo de um teto definido por plano.
- **Observabilidade**: tempo por etapa, profundidade das filas, taxa de erro e custo por vídeo.

## Restrições
- O provedor de IA tem limite de requisições por minuto, latência variável e custo por chamada.
- GPUs são caras e limitadas; não é viável manter capacidade ociosa para picos.
- Time pequeno, sem equipe dedicada de infraestrutura.
- Arquivos de mídia de vários GB não devem trafegar pela API.
- Materiais dos usuários só podem ser usados para gerar o vídeo e devem ser excluídos a pedido (LGPD).

## Detalhes e Pistas de Implementação
- Modele cada vídeo como um **workflow com checkpoints**: o resultado de cada etapa (roteiro, áudio, cenas) é salvo em object storage e referenciado no estado do job.
- Separe **filas por perfil de carga** (chamadas à IA, normalização de mídia, renderização em GPU, codificação, notificação) com pools de workers independentes.
- Controle a vazão para o provedor de IA com um **rate limiter global** (token bucket) e fila de espera, em vez de deixar cada worker tentar e falhar.
- Implemente **fair scheduling**: filas por plano/prioridade e limites de concorrência por cliente.
- Use **instâncias spot/preemptíveis** para renderização, com checkpoint por cena para tolerar interrupções.
- Faça o upload de mídia direto ao storage com **URLs pré-assinadas**.
- Substitua o polling por **SSE/WebSocket** ou notificações push.
- Debite a cota com uma **reserva** no início e confirmação no final, para não cobrar jobs que falharam por culpa da plataforma.

## Extensões / Perguntas de Reflexão (Opcional)
- Se o provedor de IA ficar fora por 2 horas, o que fazer com os jobs na fila? Trocar de provedor? Pausar?
- Como estimar o custo de um vídeo **antes** de processá-lo para bloquear quem excederia a cota?
- Renderizar as cenas em paralelo e juntar no final vale a pena? Quais os riscos?
- Como lidar com um template novo que tem um bug e faz todos os renders falharem?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Usuário] --> API[API - cria job, cotas]
  U -- upload pré-assinado --> OS[(Object Storage)]
  API --> WF[Orquestrador do Workflow - estado + checkpoints]
  WF --> JDB[(Jobs e Etapas)]

  WF --> QAI[[Fila IA]] --> RL{Rate Limiter Global} --> AIW[Workers IA] --> AIP[Provedor de IA Generativa]
  WF --> QN[[Fila Normalização]] --> NW[Workers de Mídia - CPU]
  WF --> QR[[Fila Renderização - por plano]] --> RW[Workers GPU - spot]
  WF --> QE[[Fila Codificação]] --> EW[Workers de Codificação]
  WF --> MOD[Moderação]

  AIW --> OS
  NW --> OS
  RW --> OS
  EW --> OS
  OS --> CDN[CDN - links temporários]

  WF -- eventos de progresso --> RTN[SSE / WebSocket / Push] --> U
```

## Desafio

Escalar o sistema para:

* 5 mil vídeos por dia
* 100 mil vídeos por dia
* 1 milhão de vídeos por dia, com clientes corporativos gerando campanhas personalizadas em massa (um vídeo por destinatário)
