## Título: Apuração de Campanhas de Incentivo de Vendas

**Nível:** INTERMEDIÁRIO  
**Temas:** Pipelines de dados, data lake em camadas, versionamento de regras, motor de cálculo, linhagem de dados, auditoria, multi-tenancy, processamento em lote vs. incremental

## Resumo do Problema

Uma empresa de **incentivo de vendas** cria campanhas para indústrias e distribuidores: vendedores das redes de revenda acumulam pontos ou prêmios ao bater metas (ex.: "venda 200 unidades do produto X no trimestre e ganhe R$ 500"). Cada cliente tem várias campanhas simultâneas, cada uma com **regras próprias** de metas, faixas de premiação, elegibilidade e período de apuração.

Os dados de vendas vêm de uma **plataforma de incentivos de terceiros**, que não pode ser alterada. Hoje analistas extraem relatórios manualmente e consolidam em planilhas para calcular os prêmios. O processo é lento, cheio de erros e **impossível de auditar** quando um vendedor contesta um resultado. Com o crescimento para **400 campanhas ativas** e **50 mil participantes**, o processo manual deixou de ser viável.

O desafio é construir uma plataforma que receba os eventos de venda continuamente, aplique as regras de cada campanha e calcule os prêmios de forma **automática, rastreável e reproduzível**.

## Requisitos Funcionais
- Ingestão contínua de eventos de venda e engajamento da plataforma de terceiros (API e arquivos).
- Cadastro de campanhas com **regras versionadas** (metas, faixas, elegibilidade, período).
- Motor de cálculo de premiação por participante e campanha.
- Fechamento de campanha: congelar dados e regras, calcular e aprovar os prêmios.
- **Histórico auditável**: para cada prêmio, saber quais vendas e qual versão de regra geraram o resultado.
- API de consulta para o **portal do participante** (progresso parcial e resultado final).
- Recalcular uma campanha quando uma venda for corrigida ou estornada antes do fechamento.

## Requisitos Não Funcionais
- **Desempenho**: fechamento de campanha em menos de 2 horas para até 50 mil participantes.
- **Atualização**: progresso parcial no portal com até 1 hora de defasagem.
- **Rastreabilidade**: linhagem completa do dado bruto até o prêmio.
- **Isolamento**: dados de um cliente nunca são acessíveis por outro.
- **Disponibilidade**: 99,5% para o portal.
- **Custo**: armazenamento e processamento que cresçam proporcionalmente à base, com equipe de dados pequena.

## Restrições
- A plataforma de incentivos de terceiros não pode ser alterada e tem limites de requisição.
- Dados de participantes são pessoais e sensíveis (LGPD).
- A empresa já usa um provedor de nuvem e deve manter compatibilidade com ele.

## Detalhes e Pistas de Implementação
- Organize os dados em **camadas**: bruto (como chegou, imutável), tratado (limpo e deduplicado) e agregado (pronto para cálculo e consulta).
- Guarde o dado bruto **imutável** para permitir reprocessamento e auditoria.
- Versione as regras: o fechamento sempre referencia uma **versão congelada** da regra e um **snapshot** dos dados.
- Compare um motor de regras **declarativo** (regras como configuração) com regras **em código**. Qual atende melhor a muitos clientes com regras diferentes?
- Use um **orquestrador de pipelines** para as etapas de ingestão, tratamento, cálculo e publicação.
- Para o portal, mantenha uma base de leitura separada (modelo de leitura), atualizada após cada processamento.
- Particione os dados por **cliente e período** para isolamento e desempenho.

## Extensões / Perguntas de Reflexão (Opcional)
- O que acontece se uma regra for corrigida depois do fechamento e do pagamento? Como registrar ajustes?
- Processamento incremental (só vendas novas) ou recálculo completo? Quando cada um compensa?
- Como explicar para um vendedor, de forma simples, por que ele não ganhou o prêmio?
- Como detectar fraude (ex.: vendas lançadas e estornadas só para bater meta)?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  EXT[Plataforma de Incentivos de Terceiros] --> ING[Ingestão - API e Arquivos]
  ING --> BRZ[(Camada Bruta - imutável)]
  BRZ --> TRT[Tratamento / Deduplicação]
  TRT --> SLV[(Camada Tratada)]

  REG[Cadastro de Campanhas] --> RV[(Regras Versionadas)]

  SLV --> CALC[Motor de Cálculo]
  RV --> CALC
  CALC --> GLD[(Camada Agregada - resultados por participante)]
  CALC --> LIN[(Linhagem e Auditoria)]

  ORQ[Orquestrador de Pipelines] -.-> ING
  ORQ -.-> TRT
  ORQ -.-> CALC

  GLD --> READ[(Base de Leitura)]
  PORTAL[Portal do Participante] --> API[API de Consulta] --> READ
```

## Desafio

Escalar o sistema para:

* 400 campanhas / 50 mil participantes
* 4.000 campanhas / 500 mil participantes
* 40.000 campanhas / 5 milhões de participantes com progresso em tempo quase real
