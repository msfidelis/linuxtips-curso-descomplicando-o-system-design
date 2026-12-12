# Upload e Redimensionamento de Fotos para Classificados

**Nível:** básico  
**Tema(s):** object storage, URLs pré-assinadas, processamento assíncrono, filas, CDN, separação de leitura e escrita  
**Resumo do problema:**  
Um site regional de classificados (carros, imóveis e itens usados) permite que cada anúncio tenha até **10 fotos**. Hoje as imagens são enviadas para a própria API, gravadas no disco do servidor e servidas em tamanho original. O resultado: servidores com disco cheio, uploads que travam a API, páginas lentas no celular e impossibilidade de escalar horizontalmente, porque cada foto está no disco de uma máquina diferente.

O time precisa redesenhar o fluxo de **upload, processamento e entrega** de imagens. O volume inicial é de cerca de **5 mil novos anúncios por dia** e **2 milhões de visualizações de imagens por dia**.

## Requisitos Funcionais
- Permitir upload de até **10 fotos por anúncio**, com no máximo **15 MB** cada (JPEG, PNG, HEIC, WebP).
- Gerar automaticamente **3 variações** de cada foto: thumbnail (200px), média (800px) e grande (1600px), em formato otimizado para web.
- Remover metadados sensíveis (EXIF com **geolocalização**) antes de publicar.
- Permitir **reordenar** e **excluir** fotos de um anúncio.
- Exibir um estado de "processando" enquanto as variações não estiverem prontas.
- Remover as imagens quando o anúncio for excluído ou expirar (após 90 dias).

## Requisitos Não Funcionais
- **Latência de entrega**: p95 < 200 ms para carregar uma imagem no Brasil.
- **Tempo de processamento**: variações prontas em até **30 segundos** após o upload.
- **Disponibilidade**: 99,5% mensal para upload; 99,9% para visualização.
- **Escalabilidade**: a API não deve trafegar os bytes das imagens.
- **Segurança**: apenas o dono do anúncio pode enviar ou excluir fotos; validar tipo real do arquivo (não apenas a extensão).
- **Custo**: armazenamento barato e com ciclo de vida; minimizar tráfego de saída usando cache.

## Restrições
- O time tem 3 pessoas e prefere **serviços gerenciados** a manter infraestrutura própria.
- O app mobile tem conexões instáveis: uploads precisam tolerar falhas e retomadas.

## Detalhes e Pistas de Implementação
- Use **URLs pré-assinadas** para que o cliente envie a imagem **direto ao object storage**, sem passar pela API.
- O evento de "objeto criado" no bucket pode publicar uma mensagem em uma **fila**, consumida por **workers** de redimensionamento.
- Separe buckets (ou prefixos) para **originais** (privado) e **processadas** (público via CDN).
- Garanta **idempotência** no worker: o que acontece se a mesma mensagem for processada duas vezes?
- Defina uma estrutura de chave previsível, ex.: `ads/{adId}/{photoId}/{size}.webp`.
- Use regras de **ciclo de vida** do storage para mover originais antigos para classes mais baratas ou excluí-los.
- Uma **DLQ** ajuda a separar imagens corrompidas sem travar a fila.

## Extensões / Perguntas de Reflexão (Opcional)
- Vale gerar as variações **sob demanda** (na primeira requisição, com cache na CDN) em vez de antecipadamente? Quais os prós e contras?
- Como **invalidar a CDN** quando uma foto é trocada? Usar nomes versionados resolve o problema?
- Como detectar conteúdo impróprio sem atrasar a publicação do anúncio?
- O que muda se o site passar a aceitar **vídeos curtos**?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Client
    U[App / Navegador]
  end

  subgraph API
    GW[API Gateway]
    ADS[Serviço de Anúncios]
  end

  subgraph Storage
    ORIG[(Bucket Originais - privado)]
    PROC[(Bucket Processadas)]
    DB[(Banco de Anúncios + status das fotos)]
  end

  subgraph Processamento
    Q[[Fila de Imagens]]
    W[Workers de Redimensionamento]
    DLQ[[DLQ]]
  end

  CDN[CDN]

  U -- 1. pede URL de upload --> GW --> ADS
  ADS -- URL pré-assinada --> U
  U -- 2. PUT imagem --> ORIG
  ORIG -- evento objeto criado --> Q
  Q --> W
  W --> ORIG
  W -- variações --> PROC
  W -- status pronto --> DB
  W -- falha persistente --> DLQ
  U -- 3. GET imagens --> CDN --> PROC
```

## Desafio

Escalar o sistema para:

* 5 mil anúncios/dia e 2 milhões de visualizações/dia
* 50 mil anúncios/dia e 20 milhões de visualizações/dia
* 500 mil anúncios/dia e 200 milhões de visualizações/dia
