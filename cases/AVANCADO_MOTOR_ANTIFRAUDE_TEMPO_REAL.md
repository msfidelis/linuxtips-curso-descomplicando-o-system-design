## Título: Motor de Antifraude em Tempo Real para Autorização de Cartões

**Nível:** AVANÇADO  
**Temas:** Latência ultra-baixa, orçamento de latência (latency budget), feature store, agregações em janela (streaming), fallback, timeouts, circuit breaker, consistência eventual, shadow deployment

## Resumo do Problema

Um banco digital com **25 milhões de cartões** ativos processa as autorizações de compra das suas bandeiras. Para cada transação, a bandeira dá ao banco um prazo total de cerca de **300 ms** para responder "aprovado" ou "negado". Dentro desse prazo, o banco precisa verificar saldo/limite, regras de bloqueio e calcular um **score de fraude**.

O motor de antifraude atual é um serviço que consulta o banco relacional de transações para calcular, a cada compra, informações como "quantas compras este cartão fez na última hora" ou "qual a distância da última compra presencial". Em dias normais ele responde em 120 ms; na Black Friday, chegou a 900 ms. Como as transações estouravam o tempo, o banco configurou a bandeira para **aprovar automaticamente** em caso de timeout, e o prejuízo com fraude no período foi de R$ 18 milhões.

O desafio é projetar um **motor de antifraude** que calcule o score com latência previsível, use dados comportamentais atualizados em segundos e tenha um comportamento de falha definido e seguro.

## Requisitos Funcionais
- Receber cada solicitação de autorização com dados da transação (valor, estabelecimento, MCC, país, canal, dispositivo) e retornar um **score de risco** e uma **decisão** (aprovar, negar, desafiar com 3DS/notificação no app).
- Calcular **features comportamentais** em janelas de tempo: número de transações em 1 min/1h/24h, valor total por janela, quantidade de estabelecimentos distintos, países distintos.
- Executar **regras determinísticas** configuráveis pelo time de fraude (ex.: negar compras acima de R$ 5 mil em MCC de alto risco para cartões com menos de 7 dias).
- Executar um **modelo de machine learning** sobre as features.
- Permitir que o time de fraude publique novas regras e versões de modelo **sem deploy** do serviço.
- Registrar a decisão, as features usadas e a versão do modelo para **auditoria** e treinamento futuro.
- Receber o feedback de **chargebacks** e contestações para rotular transações como fraude.

## Requisitos Não Funcionais
- **Latência**: p99 < **50 ms** para o motor de antifraude (o restante do orçamento de 300 ms é usado por outros passos).
- **Throughput**: 8 mil transações/segundo em média; picos de **40 mil/segundo**.
- **Atualização das features**: uma transação deve ser refletida nas features do cartão em até **2 segundos**.
- **Disponibilidade**: 99,99%; o motor nunca pode ser o motivo de uma autorização não ser respondida.
- **Comportamento em falha**: fallback explícito e configurável por segmento (não simplesmente "aprovar tudo").
- **Auditoria e explicabilidade**: toda decisão deve ser reproduzível (quais regras/features/modelo levaram ao resultado).
- **Segurança e compliance**: dados de cartão conforme PCI-DSS; PAN nunca armazenado em claro.

## Restrições
- O banco relacional de transações é usado pela fatura e pelo extrato e **não pode** receber a carga de consultas do antifraude.
- O time de ciência de dados treina modelos em Python; o serviço de autorização é escrito em Go.
- A bandeira não reenvia a transação em caso de timeout.

## Detalhes e Pistas de Implementação
- Faça um **latency budget** detalhado: quanto tempo cada etapa (rede, leitura de features, regras, inferência do modelo, gravação) pode consumir.
- Separe o **caminho síncrono** (leitura de features pré-calculadas + regras + inferência) do **caminho assíncrono** (atualização de features e persistência da decisão).
- Use um **processamento de streaming** para manter agregações em janelas deslizantes por cartão e gravá-las em um **feature store online** (key-value de baixa latência).
- Considere o **"tempo de leitura das próprias escritas"**: a transação atual deve ser considerada nas features dela mesma? Como?
- Aplique **timeouts agressivos** em cada dependência e defina um **fallback em camadas**: modelo completo → modelo simplificado → apenas regras → decisão padrão por segmento de risco.
- Carregue regras e modelos **em memória** no serviço e recarregue a quente a partir de um repositório versionado.
- Use **shadow mode** para novas versões de modelo: rodar em paralelo, registrar o resultado, mas não decidir.
- Grave a decisão de forma assíncrona (fila/stream) para não impactar a latência.

## Extensões / Perguntas de Reflexão (Opcional)
- Qual o custo de negócio de um **falso positivo** (bloquear uma compra legítima) comparado a um **falso negativo**? Como isso influencia o fallback?
- Como evitar **training-serving skew** (features calculadas de forma diferente no treino e em produção)?
- Como replicar o feature store em **múltiplas zonas/regiões** sem estourar a latência?
- Como detectar fraudes coordenadas que envolvem **muitos cartões diferentes** em um mesmo estabelecimento?
- Como testar a carga de 40 mil TPS de forma realista sem usar dados reais de cartão?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  BAND[Bandeira] --> AUTH[Serviço de Autorização]

  subgraph Caminho Síncrono - p99 50ms
    AUTH --> FE[Motor de Antifraude]
    FE --> FS[(Feature Store Online - Key-Value)]
    FE --> RULES[Regras em Memória]
    FE --> ML[Inferência do Modelo em Memória]
    FE -. timeout/falha .-> FB[Fallback em Camadas]
  end

  AUTH -- decisão --> BAND

  subgraph Caminho Assíncrono
    AUTH -- transação + decisão --> STR[[Stream de Transações]]
    STR --> AGG[Processador de Streaming - janelas 1m/1h/24h]
    AGG --> FS
    STR --> LAKE[(Data Lake - Auditoria e Treinamento)]
    CB[Chargebacks / Contestações] --> LAKE
  end

  subgraph Gestão
    DS[Ciência de Dados] --> REG[(Registro de Modelos e Regras Versionados)]
    LAKE --> DS
    REG -. hot reload .-> RULES
    REG -. hot reload .-> ML
  end
```

## Desafio

Escalar o sistema para:

* 8 mil TPS (dia normal)
* 40 mil TPS (Black Friday)
* 200 mil TPS (processamento como serviço para outros emissores, multi-tenant)
