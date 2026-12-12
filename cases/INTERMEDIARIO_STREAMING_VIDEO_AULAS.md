## Título: Plataforma de Vídeo-Aulas com Transcodificação e Controle de Progresso

**Nível:** INTERMEDIÁRIO  
**Temas:** Pipelines assíncronos, transcodificação, streaming adaptativo (HLS/DASH), CDN, URLs assinadas, escrita intensiva, batching, BFF

## Resumo do Problema

Uma escola online de tecnologia tem **120 mil alunos ativos**, cerca de **300 cursos** e **15 mil vídeo-aulas**. Os vídeos são enviados pelos instrutores em alta resolução (arquivos de 2 a 10 GB) e hoje são entregues como um único arquivo MP4 servido diretamente de um bucket. Alunos com internet móvel reclamam de travamentos constantes, e o custo de tráfego de saída é o maior item da conta de nuvem.

Além disso, o app salva o **progresso do aluno** (em que segundo de cada aula ele parou) com uma chamada a cada 5 segundos, diretamente no banco relacional principal. Nos horários de pico (noite e domingo), esse fluxo gera milhares de escritas por segundo e já causou lentidão em outras funcionalidades, como checkout e emissão de certificados.

O desafio é projetar o pipeline de **ingestão e entrega de vídeo** e o fluxo de **progresso de aulas** de forma escalável e economicamente viável.

## Requisitos Funcionais
- Instrutores fazem upload de vídeos grandes com suporte a **retomada** em caso de falha.
- Cada vídeo é **transcodificado** em múltiplas resoluções (360p, 720p, 1080p) e empacotado para **streaming adaptativo**.
- Geração automática de **thumbnail** e **legendas** (transcrição automática opcional).
- Somente alunos **matriculados** no curso podem assistir aos vídeos.
- Salvar e recuperar o **progresso** de cada aluno em cada aula ("continuar de onde parou").
- Marcar a aula como **concluída** ao atingir 90% do vídeo; ao concluir 100% das aulas, liberar o **certificado**.

## Requisitos Não Funcionais
- **Tempo de publicação**: vídeo de 1 hora disponível em até **30 minutos** após o upload.
- **Início de reprodução**: p95 < 2 segundos.
- **Concorrência**: até **25 mil alunos assistindo simultaneamente** nos picos.
- **Progresso**: até 5.000 atualizações/segundo; perda máxima aceitável de **10 segundos** de progresso em caso de falha.
- **Disponibilidade**: 99,9% para reprodução.
- **Segurança**: dificultar download e compartilhamento de links dos vídeos.
- **Custo**: reduzir o tráfego de saída da origem em pelo menos 80%.

## Restrições
- O banco relacional principal continua sendo usado para matrículas, pagamentos e certificados.
- O time não quer manter servidores de transcodificação ligados 24h: a carga de upload é esporádica.

## Detalhes e Pistas de Implementação
- Use **upload multipart** direto para o object storage com URLs pré-assinadas.
- O evento de upload concluído dispara um **pipeline de transcodificação** (fila + workers efêmeros, serverless ou serviço gerenciado).
- Divida o vídeo em **segmentos** (HLS/DASH) para que o player alterne a qualidade conforme a banda do aluno.
- Sirva os segmentos via **CDN** com **URLs ou cookies assinados** de curta duração.
- Para o progresso, avalie um armazenamento **key-value** otimizado para escrita (chave `alunoId:aulaId`) e grave no banco relacional apenas eventos relevantes (aula concluída).
- Considere **batching** no cliente (enviar a cada 15–30s e ao pausar/fechar) e **last-write-wins**.
- Um **BFF** pode agregar dados do curso, progresso e permissões em uma única chamada para a tela do player.

## Extensões / Perguntas de Reflexão (Opcional)
- Como tratar o aluno que assiste a mesma aula em **dois dispositivos** ao mesmo tempo?
- Como evitar que alunos "pulem" para o final do vídeo para ganhar o certificado?
- Vale a pena transcodificar todas as resoluções de imediato, ou gerar 1080p apenas para vídeos populares?
- Como dar suporte a **aulas ao vivo** no futuro? O que muda na arquitetura?
- Como usar os dados de progresso para identificar aulas em que muitos alunos desistem?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Ingestão
    INS[Instrutor] -- upload multipart --> RAW[(Bucket de Originais)]
    RAW -- evento --> TQ[[Fila de Transcodificação]]
    TQ --> TW[Workers de Transcodificação]
    TW --> HLS[(Bucket de Segmentos HLS/DASH)]
    TW --> CAT[(Catálogo de Aulas)]
  end

  subgraph Entrega
    AL[Aluno - Player] --> BFF[BFF do Player]
    BFF --> AUTH[Serviço de Matrículas]
    BFF -- URL/cookie assinado --> AL
    AL -- segmentos --> CDN[CDN] --> HLS
  end

  subgraph Progresso
    AL -- progresso em lote --> PS[Serviço de Progresso]
    PS --> KV[(Key-Value de Progresso)]
    PS -- aula.concluida --> BUS[[Mensageria]]
    BUS --> CERT[Serviço de Certificados]
    CERT --> RDB[(Banco Relacional Principal)]
  end
```

## Desafio

Escalar o sistema para:

* 25 mil alunos simultâneos
* 250 mil alunos simultâneos
* 2,5 milhões de alunos simultâneos (lançamento de curso gratuito com divulgação massiva)
