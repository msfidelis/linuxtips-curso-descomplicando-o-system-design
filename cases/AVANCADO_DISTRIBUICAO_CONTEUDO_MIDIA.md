## Título: Workflow de Distribuição de Conteúdo Audiovisual para Parceiros

**Nível:** AVANÇADO  
**Temas:** Workflows de longa duração, orquestração, agregação de eventos fora de ordem, versionamento, idempotência, reprocessamento parcial, entrega para múltiplos destinos, isolamento de falhas, auditoria

## Resumo do Problema

Uma produtora e distribuidora de conteúdo audiovisual (séries, filmes, documentários) licencia seus títulos para **dezenas de parceiros**: plataformas de streaming, operadoras de TV, companhias aéreas. Para cada título, é preciso entregar um **pacote de mídia** completo: vídeo principal, trilhas de áudio em vários idiomas, legendas, thumbnails, artes, metadados editoriais e arquivos técnicos. Cada parceiro exige **formatos, codecs e especificações diferentes**.

Os arquivos (assets) chegam de diferentes equipes, estúdios e fornecedores, de forma **assíncrona e fora de ordem**, em buckets de armazenamento de objetos. A legenda em espanhol pode chegar semanas depois do vídeo; uma arte pode ser substituída três vezes; o vídeo pode ser corrigido depois de já ter sido entregue a 5 parceiros.

Hoje o processo é coordenado por planilhas e scripts. Erros frequentes: entregas com versões erradas, parceiros recebendo o mesmo arquivo várias vezes, reprocessamento completo de um título de 2 horas por causa de uma legenda corrigida, e falta de visibilidade sobre o que foi entregue para quem.

## Requisitos Funcionais
- Consumir eventos de criação e atualização de arquivos nos buckets de entrada.
- Identificar o **tipo** de asset e associá-lo ao título/pacote correto.
- Manter o **estado** de cada pacote (o que já chegou, o que falta, o que foi processado e entregue).
- **Versionar** assets; distinguir criação inicial de atualização.
- Iniciar o processamento quando houver o **mínimo necessário** para cada parceiro (regras de prontidão).
- Executar processamento específico por tipo (transcodificação, conversão de legenda, validação técnica de áudio).
- **Reprocessar parcialmente** apenas o que mudou.
- Entregar para múltiplos parceiros e registrar o status de entrega por parceiro e por versão.
- **Reenvio seletivo** de arquivos para um parceiro.
- Suportar múltiplas **versões editoriais** do mesmo título (versão do cinema, versão para TV, versão para avião).

## Requisitos Não Funcionais
- **Escalabilidade**: centenas de títulos em processamento paralelo; picos de milhares de eventos por minuto em lançamentos.
- **Resiliência**: workflows que duram semanas precisam sobreviver a reinícios e deploys.
- **Consistência**: um parceiro nunca recebe uma combinação de versões inconsistente (ex.: legenda da versão nova com vídeo da versão antiga).
- **Idempotência**: eventos duplicados e retries não geram processamento ou entrega duplicada.
- **Eficiência**: não reprocessar o que não mudou (transcodificação é cara).
- **Isolamento**: falha de um parceiro ou de um tipo de processamento não bloqueia os demais.
- **Auditoria**: histórico completo do ciclo de vida de cada asset e entrega.
- **Segurança**: controle de acesso aos assets (conteúdo não lançado é sigiloso) e transferência segura para parceiros.

## Restrições
- Os eventos de armazenamento podem ser duplicados, atrasados ou fora de ordem.
- Os parceiros usam diferentes métodos de recebimento (APIs, transferência de arquivos, buckets próprios) e têm janelas e limites próprios.
- Transcodificação usa recursos caros e limitados.

## Detalhes e Pistas de Implementação
- Use um **motor de workflows duráveis** (ou uma máquina de estados persistida) para coordenar o pacote ao longo de dias ou semanas.
- Modele cada pacote como um **agregado** com versões de assets; cada entrega referencia um **manifesto** imutável (lista exata de versões).
- Identifique assets por **hash de conteúdo** para detectar re-uploads idênticos.
- Use **debounce** de eventos: espere um curto período de estabilidade antes de iniciar o processamento, para agrupar várias alterações.
- Monte um **grafo de dependências** entre saídas e entradas (ex.: o pacote do parceiro X depende do vídeo transcodificado no perfil Y e das legendas convertidas) para recalcular apenas o que foi afetado.
- Separe **filas e workers por tipo de processamento** e **por parceiro** (bulkhead).
- Registre o histórico como **eventos** (event sourcing leve) para auditoria e reconstrução do estado.

## Extensões / Perguntas de Reflexão (Opcional)
- O que acontece se o vídeo for corrigido no meio de uma entrega em andamento para um parceiro?
- Como representar "versões editoriais" sem duplicar todos os assets?
- Como priorizar um lançamento mundial que precisa ser entregue a 40 parceiros na mesma data?
- Como dar autonomia para um parceiro reconsultar ou reenviar entregas sem acionar a equipe interna?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  SRC[Estúdios / Fornecedores / Equipes] --> BKT[(Buckets de Entrada)]
  BKT -- eventos --> ING[Ingestão de Eventos - dedup + classificação]
  ING --> WF[Workflow do Pacote - estado durável]
  WF --> PKG[(Pacotes, Versões e Manifestos)]

  WF --> QT[[Fila Transcodificação]] --> WT[Workers de Vídeo]
  WF --> QL[[Fila Legendas/Áudio]] --> WL[Workers de Legenda e Áudio]
  WF --> QV[[Fila Validação Técnica]] --> WV[Validadores]
  WT --> OUT[(Storage de Saída)]
  WL --> OUT

  WF --> QP1[[Entrega Parceiro A]] --> D1[Parceiro A]
  WF --> QP2[[Entrega Parceiro B]] --> D2[Parceiro B]
  WF --> HIST[(Histórico de Eventos e Entregas)]
  PORT[Painel de Operação] --> PKG
  PORT --> HIST
```

## Desafio

Escalar o sistema para:

* 200 títulos/mês / 20 parceiros
* 2.000 títulos/mês / 100 parceiros
* Catálogo histórico de 50 mil títulos sendo redistribuído para um novo parceiro em 3 meses
