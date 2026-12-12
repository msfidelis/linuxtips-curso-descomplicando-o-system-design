## Título: Conversão Cambial em Tempo Real na Autorização de Compras Internacionais

**Nível:** INTERMEDIÁRIO  
**Temas:** Cache com expiração controlada, fallback, consistência financeira, auditoria, imutabilidade, integração com provedores externos instáveis, configuração em tempo real

## Resumo do Problema

Uma instituição financeira digital opera contas e cartões em vários países da América Latina. Hoje o fluxo de **autorização de compras** trabalha com uma única moeda base. A empresa quer permitir que o cliente compre em **moeda local** (peso colombiano, peso mexicano, sol peruano etc.) usando o saldo guardado em **outra moeda** (por exemplo, dólar), e também pagar compras via **QR Code** em qualquer país onde atua.

Para isso, cada autorização precisa converter o valor da compra no momento em que ela acontece: obter a **taxa de câmbio** de um provedor externo, aplicar uma **margem (markup)** definida pela área financeira, calcular a **taxa final** e usar esse valor para verificar e reservar saldo.

O fluxo de autorização tem um tempo máximo de resposta rígido. A conversão **não pode aumentar** esse tempo, não pode parar quando o provedor de câmbio estiver fora do ar e precisa ser **totalmente rastreável**: diferenças entre o valor autorizado, o valor capturado e eventuais estornos geram prejuízo e disputas.

## Requisitos Funcionais
- Permitir compras em moeda local, convertendo o valor para a moeda do saldo do cliente.
- Consultar periodicamente as taxas de câmbio em um ou mais provedores externos.
- Aplicar um **markup configurável** por moeda, país ou produto.
- Calcular a **taxa final** e usá-la na autorização.
- Persistir, para cada transação, a **taxa de câmbio**, o **markup**, a **taxa final**, a origem e o horário da cotação.
- Alterar o markup por meio de um **endpoint administrativo** com efeito em segundos.
- Em **captura** e **estorno**, usar a mesma taxa registrada na autorização (ou regra explícita definida pelo negócio).

## Requisitos Não Funcionais
- **Latência**: a conversão deve adicionar no máximo **5 ms** ao fluxo de autorização (p99).
- **Disponibilidade**: autorizações continuam funcionando com falhas do provedor de câmbio ou da camada de cache.
- **Consistência financeira**: valores usados são **imutáveis** após a autorização e reproduzíveis em auditoria.
- **Atualização**: taxas com no máximo **60 segundos** de defasagem em condições normais; limite máximo de uso de taxa antiga definido pelo negócio (ex.: 15 minutos), após o qual a transação é recusada ou passa por regra especial.
- **Volume**: 3 mil autorizações/segundo, com picos de 5x em datas promocionais.
- **Segurança**: endpoint administrativo autenticado, com aprovação em duas etapas e trilha de auditoria.
- **Observabilidade**: idade da taxa usada, uso de fallback, divergência entre provedores, mudanças de markup.

## Restrições
- Provedores de câmbio são externos, instáveis e cobram por consulta.
- A taxa de câmbio pode variar bruscamente em momentos de crise.
- Toda decisão precisa ser explicável em uma disputa ou fiscalização.

## Detalhes e Pistas de Implementação
- Tire a consulta ao provedor do caminho crítico: um **job** atualiza as taxas periodicamente e a autorização apenas **lê** de um cache local/distribuído.
- Tenha **três níveis** de fonte: cache em memória do serviço → cache distribuído → última taxa válida persistida no banco.
- **Versione** as taxas e o markup: cada transação referencia o ID da versão usada, em vez de copiar só os números.
- Use **valores decimais** com regras de arredondamento explícitas por moeda.
- A alteração de markup pode ser propagada por **evento** para invalidar o cache de todas as instâncias.
- Defina um **circuit breaker** de mercado: se a taxa variar mais que X% em poucos minutos, congele o uso e alerte.
- Grave o registro de auditoria de forma assíncrona (outbox/stream), sem bloquear a resposta.

## Extensões / Perguntas de Reflexão (Opcional)
- Se dois provedores retornarem taxas diferentes, qual usar? Média, a mais conservadora, a do provedor principal?
- Na captura, que acontece dias depois, vale a taxa da autorização ou a do dia? Quem assume o risco cambial?
- Como testar o comportamento do sistema durante uma desvalorização brusca de 20% em uma hora?
- Como evoluir para oferecer ao cliente a **taxa travada** por alguns minutos antes de pagar um QR Code?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  subgraph Atualização de Taxas
    JOB[Job de Cotação] --> P1[Provedor de Câmbio A]
    JOB --> P2[Provedor de Câmbio B]
    JOB --> RDB[(Taxas Versionadas)]
    JOB --> DC[(Cache Distribuído)]
    ADM[Admin de Markup] --> RDB
    ADM -- markup.alterado --> BUS[[Eventos]]
    BUS -. invalida .-> LC
  end

  subgraph Autorização - caminho crítico
    NET[Rede de Cartões / QR Code] --> AUTH[Serviço de Autorização]
    AUTH --> FX[Módulo de Conversão]
    FX --> LC[Cache em Memória]
    LC -- miss --> DC
    DC -- falha --> RDB
    AUTH --> BAL[Saldo / Reserva]
  end

  AUTH -- transação + versão da taxa --> OUT[[Outbox / Stream de Auditoria]]
  OUT --> AUD[(Registro Imutável de Conversões)]
```

## Desafio

Escalar o sistema para:

* 3 países / 3 mil autorizações por segundo
* 10 países / 15 mil autorizações por segundo
* Operação global com dezenas de moedas e autorização em múltiplas regiões
