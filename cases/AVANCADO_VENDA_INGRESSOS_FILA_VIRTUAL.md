## Título: Venda de Ingressos para Grandes Eventos com Fila Virtual

**Nível:** AVANÇADO  
**Temas:** Picos extremos, fila virtual (waiting room), controle de admissão, contenção de inventário, hot keys, antifraude e bots, reservas com expiração, capacity planning, degradação graciosa

## Resumo do Problema

Uma plataforma de venda de ingressos foi escolhida para vender a turnê de uma banda internacional no Brasil: **6 shows**, **480 mil ingressos** no total, divididos em setores com preços diferentes e **lugares marcados** nas arquibancadas. A expectativa do mercado é de **3 a 5 milhões de pessoas** tentando comprar nos primeiros 10 minutos após a abertura das vendas.

Na última venda desse porte, a plataforma caiu em menos de 2 minutos. Usuários viram erros 502, outros conseguiram escolher o lugar mas perderam no pagamento, alguns lugares foram **vendidos duas vezes** e cambistas usando bots compraram milhares de ingressos. O caso virou notícia nacional, e o Procon abriu uma investigação.

O desafio é projetar um sistema que **controle a entrada** de usuários de forma justa, venda cada lugar **exatamente uma vez**, resista a bots e mantenha a experiência previsível mesmo com uma demanda 10x maior que a oferta.

## Requisitos Funcionais
- Uma **fila virtual** antes do início da venda, com posição estimada e tempo de espera exibidos ao usuário.
- Usuários que entraram na fila **antes** da abertura são sorteados aleatoriamente; quem chega depois vai para o fim da fila.
- Admissão controlada: apenas N usuários por vez podem estar ativamente comprando.
- Escolha de **setor** (pista) ou **lugar marcado** (arquibancada) em um mapa interativo com disponibilidade quase em tempo real.
- **Reserva temporária** dos ingressos selecionados por **8 minutos** para concluir o pagamento; após isso, retornam ao estoque.
- Limite de **4 ingressos por CPF** por show; venda nominal com validação de documento.
- Emissão do ingresso digital (QR Code dinâmico) após a confirmação do pagamento.

## Requisitos Não Funcionais
- **Zero overselling**: nenhum lugar pode ser vendido duas vezes.
- **Pico de acesso**: 5 milhões de usuários conectados à fila; até **1 milhão de requisições/segundo** no edge na abertura.
- **Justiça**: a ordem de admissão deve ser auditável e resistente a manipulação (ex.: abrir várias abas, limpar cookies).
- **Disponibilidade**: a fila virtual não pode cair; se o backend de compra degradar, a fila deve reduzir o ritmo de admissão em vez de deixar o sistema falhar.
- **Latência**: p95 < 500 ms para reservar um lugar após admitido.
- **Segurança**: detecção e bloqueio de bots, rate limiting por dispositivo, CPF e IP, proteção contra DDoS.
- **Observabilidade**: taxa de admissão, tamanho da fila, reservas ativas, conversão por etapa e saturação de cada componente em tempo real.

## Restrições
- O gateway de pagamento suporta no máximo **2.000 autorizações por segundo**.
- O serviço de validação de CPF é externo, com latência média de 300 ms.
- A infraestrutura deve ser provisionada com antecedência (o autoscaling reativo não é rápido o suficiente para o pico).

## Detalhes e Pistas de Implementação
- A fila virtual deve ser servida majoritariamente pelo **edge/CDN** com páginas estáticas e um **token assinado** que indica posição e momento de admissão.
- O **controle de admissão** (taxa de saída da fila) deve ser ajustado dinamicamente com base em métricas de saturação do backend (backpressure).
- O inventário de lugares é um problema clássico de **hot key**: milhares de pessoas disputando os mesmos setores. Avalie particionar o inventário por **setor/bloco** e usar operações atômicas (ex.: `DECR`/scripts Lua no Redis) ou lock por lugar.
- Separe o **estado quente** (reservas temporárias em memória com TTL) do **estado durável** (venda confirmada no banco transacional).
- O mapa de lugares pode ser servido via **CQRS**: modelo de leitura eventualmente consistente, atualizado por eventos, com confirmação definitiva apenas na reserva.
- A expiração da reserva deve devolver o lugar ao estoque de forma **idempotente**, mesmo se o pagamento for aprovado no último segundo.
- Defina **cenários de degradação**: desligar o mapa interativo e usar alocação automática do "melhor lugar disponível" se o serviço de mapas saturar.
- Faça um **capacity planning** explícito com base na teoria das filas: taxa de chegada, tempo médio de compra e número de compradores ativos simultâneos.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual o número ideal de usuários admitidos simultaneamente? Como calcular a partir do tempo médio de compra e do limite do gateway de pagamento?
- O que fazer com quem estava na etapa de pagamento quando o gateway caiu?
- Como garantir que um usuário com várias abas abertas não tenha vantagem na fila?
- Como executar um **teste de carga** realista para um evento que acontece uma única vez?
- Como evoluir a arquitetura para usar **cell-based architecture**, isolando cada show em sua própria célula?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Usuários / Bots] --> EDGE[CDN + WAF + Anti-bot]

  subgraph Fila Virtual
    EDGE --> WR[Waiting Room - página estática + token assinado]
    WR --> ADM[Controlador de Admissão]
    ADM --> QS[(Estado da Fila)]
  end

  subgraph Compra
    ADM -- token de acesso --> GW[API Gateway - valida token]
    GW --> MAP[Serviço de Mapa de Lugares - leitura CQRS]
    GW --> RES[Serviço de Reservas]
    RES --> HOT[(Inventário Quente - TTL 8 min, particionado por setor)]
    RES --> CPF[Validação de CPF Externa]
    GW --> PAY[Serviço de Pagamentos]
    PAY --> PGW[Gateway de Pagamento - 2.000 aut/s]
    PAY --> TDB[(Banco Transacional - Vendas Confirmadas)]
  end

  RES -- reserva.criada / expirada --> BUS[[Mensageria]]
  PAY -- venda.confirmada --> BUS
  BUS --> MAP
  BUS --> TKT[Emissão de Ingressos QR]

  OBS[(Métricas de Saturação)] -. backpressure .-> ADM
  RES -.-> OBS
  PAY -.-> OBS
```

## Desafio

Projetar o sistema para:

* Show regional: 20 mil ingressos / 100 mil interessados
* Turnê nacional: 480 mil ingressos / 5 milhões de interessados
* Festival internacional com venda simultânea em 5 países: 2 milhões de ingressos / 30 milhões de interessados
