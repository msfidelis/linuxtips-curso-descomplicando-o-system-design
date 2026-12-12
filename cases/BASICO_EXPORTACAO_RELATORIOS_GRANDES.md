# Exportação Assíncrona de Relatórios Grandes

**Nível:** básico  
**Tema(s):** processamento assíncrono, jobs em background, streaming de dados, paginação, object storage, URLs temporárias, timeouts  
**Resumo do problema:**  
Um sistema administrativo permite que usuários exportem relatórios em **Excel/CSV** e **PDF**. Hoje a exportação é síncrona: o front-end chama a API, a API consulta o banco, monta o arquivo inteiro em memória e devolve na mesma requisição.

Isso funcionava com poucos dados, mas hoje dois cenários falham com frequência:
- Exportar **registros de log** de um período retorna mais de **500 mil linhas** de um banco NoSQL. A conexão é cortada por timeout antes do arquivo ficar pronto.
- Gerar um **relatório PDF** a partir de um template HTML e anexar a ele outros PDFs relacionados (contratos, comprovantes), que ficam em um armazenamento de arquivos externo com rede lenta. O resultado final pode ter **mais de 2.000 páginas e 180 MB**.

O desafio é redesenhar a exportação para que ela seja **assíncrona, confiável e não derrube a API** que atende as demais funcionalidades.

## Requisitos Funcionais
- Solicitar uma exportação informando o tipo de relatório, filtros (ex.: data inicial e final) e formato.
- Acompanhar o **status** da exportação (na fila, processando, pronto, falhou) com percentual de progresso quando possível.
- Baixar o arquivo pronto por meio de um **link temporário**.
- Notificar o usuário (e-mail ou aviso na tela) quando o arquivo estiver pronto.
- Para relatórios PDF: gerar o documento a partir de um template e **anexar** os PDFs relacionados em ordem definida.
- Cancelar uma exportação em andamento.
- Arquivos expiram e são removidos automaticamente após 7 dias.

## Requisitos Não Funcionais
- **Latência**: a solicitação deve ser aceita em menos de 300 ms (a API apenas registra o pedido).
- **Memória**: nenhum processo deve carregar o arquivo inteiro em memória.
- **Isolamento**: exportações pesadas não podem afetar a latência das outras rotas da API nem sobrecarregar o banco principal.
- **Confiabilidade**: uma falha no meio do processamento deve permitir retentativa sem gerar arquivos corrompidos ou duplicados.
- **Volume**: até 200 exportações por dia, com picos no fechamento do mês.
- **Segurança**: o link de download deve ser individual, expirar e respeitar a permissão de quem pediu.

## Restrições
- O esquema de dados atual do banco de logs não pode ser alterado.
- O armazenamento de arquivos externo tem baixa velocidade de rede e não pode ser substituído.
- Poucos usuários usam a funcionalidade, então o custo deve ser baixo.

## Detalhes e Pistas de Implementação
- Separe a **solicitação** (API grava um job e publica numa fila) do **processamento** (workers dedicados).
- Leia os dados em **lotes/cursor** e escreva o arquivo em **streaming**, direto para o object storage com **upload multipart**.
- Para o PDF, baixe os anexos em paralelo com limite de concorrência e faça o merge **incrementalmente**, sem montar tudo em memória.
- Avalie consultar uma **réplica de leitura** em vez do banco principal.
- Para acompanhar o status, compare **polling** com SSE/WebSocket. Para poucos usuários, qual é mais simples?
- Use uma **chave de idempotência** (usuário + tipo + filtros) para evitar exportações duplicadas por cliques repetidos.

## Extensões / Perguntas de Reflexão (Opcional)
- Faz sentido **cachear** exportações idênticas pedidas por usuários diferentes? E as permissões?
- Como evitar que um único usuário enfileire 50 exportações e bloqueie os demais?
- Se o volume chegar a 50 milhões de linhas, CSV ainda é o formato certo? E dividir em vários arquivos?
- Como mostrar progresso real em uma etapa cuja duração não se conhece antes?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Front-end] -- POST /exports --> API[API]
  API --> JDB[(Tabela de Jobs)]
  API --> Q[[Fila de Exportação]]

  Q --> W[Workers de Exportação]
  W -- leitura em lotes --> RR[(Réplica de Leitura / Banco de Logs)]
  W -- anexos --> EXT[Armazenamento Externo de Arquivos]
  W -- upload multipart --> OS[(Object Storage)]
  W -- status/progresso --> JDB
  W -- pronto --> N[Notificação]

  U -- GET /exports/id --> API
  API -- link temporário --> U
  U -- download --> OS
```

## Desafio

Escalar o sistema para:

* 200 exportações/dia de até 500 mil linhas
* 5.000 exportações/dia de até 5 milhões de linhas
* Exportações de 50 milhões de linhas pedidas por clientes externos via API
