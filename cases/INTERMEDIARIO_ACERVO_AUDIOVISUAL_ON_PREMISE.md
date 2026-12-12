## Título: Acervo Audiovisual Público com Gestão e Streaming On-Premise

**Nível:** INTERMEDIÁRIO  
**Temas:** Isolamento de workloads (bulkhead), Kubernetes on-premise, armazenamento distribuído, transcodificação, streaming sem CDN externa, cache de borda próprio, separação de rotas públicas e administrativas, preservação digital

## Resumo do Problema

Uma instituição pública de memória (arquivo, museu ou emissora pública) guarda um acervo de **80 mil horas de vídeo** histórico. Ela precisa de um ecossistema com dois subsistemas:

1. **Repositório de gestão (back-office)**: arquivistas fazem upload de arquivos brutos (muitas vezes digitalizados de fitas, com dezenas a centenas de GB), catalogam metadados complexos, fazem curadoria e tratamento da mídia. Os **originais** devem ser preservados intactos para sempre e podem ser disponibilizados a pesquisadores.
2. **Plataforma de streaming (front-office)**: um serviço de vídeo sob demanda **público e gratuito**, onde a sociedade busca e assiste ao conteúdo curado em alta definição.

Por exigência legal e de soberania de dados, **toda a infraestrutura deve ser própria (on-premise)**, em Kubernetes, **sem nuvem pública e sem CDN externa**. O grande desafio é garantir que o processamento pesado do back-office (transcodificação, ingestão de arquivos enormes) **não degrade** o streaming público, e que picos de audiência (ex.: lançamento de uma coleção divulgada na TV) não afetem o trabalho dos arquivistas.

## Requisitos Funcionais
- Upload de arquivos brutos muito grandes com retomada.
- Catalogação com metadados ricos (pessoas, locais, datas, direitos de uso) e fluxo de curadoria (rascunho → revisão → aprovado).
- Pipeline de publicação: ao aprovar um item, gerar as versões de streaming e torná-lo visível no portal público.
- Portal público com busca, navegação por coleções e reprodução em qualidade adaptativa.
- Acesso de **pesquisadores** credenciados aos arquivos originais.
- Perfis de acesso distintos: curadores, pesquisadores e público.

## Requisitos Não Funcionais
- **Isolamento**: picos no streaming não afetam a gestão, e vice-versa.
- **Durabilidade**: originais nunca podem ser corrompidos ou perdidos (checagem de integridade periódica, múltiplas cópias).
- **Desempenho**: início de reprodução < 3 s; suportar 20 mil espectadores simultâneos em picos.
- **Disponibilidade**: 99,9% para o portal público.
- **Eficiência**: armazenamento com camadas (quente para streaming, frio para preservação).
- **Segurança**: rotas administrativas nunca expostas na internet; segregação por gateway.

## Restrições
- Infraestrutura 100% on-premise: proibido uso de nuvem pública ou CDN externa.
- As aplicações de gestão e streaming não têm imagens de container oficiais; precisam ser construídas e mantidas pela instituição.
- Uso obrigatório de um gateway para roteamento, separando rotas públicas e administrativas.
- Orçamento de hardware definido por licitação, com ciclos longos de compra.

## Detalhes e Pistas de Implementação
- Separe os workloads em **node pools** diferentes (ou clusters diferentes) com quotas, prioridades e limites próprios.
- Transcodificação em **workers com fila**, rodando em nós dedicados e com concorrência limitada.
- Use **storage distribuído de objetos** com replicação ou erasure coding; separe o armazenamento de originais (preservação, verificação por checksum) do de streaming.
- Sem CDN externa, construa uma **camada de cache própria** (proxies de cache na borda da rede, possivelmente em mais de um data center) para os segmentos de vídeo.
- Exponha dois gateways (ou listeners) distintos: um público e um administrativo acessível apenas pela rede interna/VPN.
- Para a busca no portal, use um **índice de busca** alimentado por eventos de publicação.

## Extensões / Perguntas de Reflexão (Opcional)
- Como planejar capacidade de armazenamento e rede quando a compra de hardware leva 6 meses?
- Como garantir preservação por décadas (formatos de arquivo, migração de mídia, checagem de bit rot)?
- Faz sentido ter um segundo data center? Como replicar centenas de TB?
- Como seria a mesma arquitetura se a restrição de nuvem fosse removida? O que mudaria primeiro?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Público
    P[Cidadãos] --> PGW[Gateway Público]
    PGW --> CACHE[Proxies de Cache de Vídeo]
    PGW --> PORTAL[Portal de Streaming]
    PORTAL --> IDX[(Índice de Busca)]
    CACHE --> HOT[(Storage Quente - segmentos)]
  end

  subgraph Interno
    A[Arquivistas / Pesquisadores] --> AGW[Gateway Administrativo - rede interna]
    AGW --> GEST[Sistema de Gestão do Acervo]
    GEST --> MDB[(Metadados e Curadoria)]
    GEST --> ORIG[(Storage de Preservação - originais)]
    GEST -- item.aprovado --> Q[[Fila de Publicação]]
    Q --> TR[Workers de Transcodificação - nós dedicados]
    TR --> ORIG
    TR --> HOT
    TR -- publicado --> IDX
  end
```

## Desafio

Escalar o sistema para:

* 80 mil horas de acervo / 20 mil espectadores simultâneos
* 300 mil horas / 100 mil espectadores simultâneos
* Rede nacional de acervos de várias instituições compartilhando a mesma plataforma
