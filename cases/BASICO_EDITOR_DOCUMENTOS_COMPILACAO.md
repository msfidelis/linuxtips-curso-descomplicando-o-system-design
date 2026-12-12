# Editor Online de Documentos Técnicos com Compilação Isolada

**Nível:** básico  
**Tema(s):** execução isolada (sandbox), filas de jobs, autosave com debounce, versionamento, object storage, limites de recursos  
**Resumo do problema:**  
Um pequeno projeto quer oferecer um **editor online de documentos técnicos** (artigos, teses, apostilas) escritos em uma linguagem de marcação que precisa ser **compilada** para gerar o PDF final (como LaTeX ou similares). O usuário edita o código-fonte no navegador, envia imagens e outros arquivos do projeto, clica em "compilar" e vê o PDF.

Hoje o protótipo é uma única aplicação rodando em um servidor simples (VPS) com o banco de dados. A compilação roda **no mesmo processo da API**, sem isolamento. Isso causa problemas: uma compilação demorada trava o servidor para todos, um documento malicioso pode ler arquivos do servidor e o salvamento automático envia uma requisição a cada tecla digitada.

O desafio é desenhar uma arquitetura simples, que caiba em poucos servidores, mas que seja **segura e responsiva**.

## Requisitos Funcionais
- Cadastro e login de usuários.
- Criar projetos, editar arquivos de texto e enviar arquivos auxiliares (imagens, bibliografia).
- **Salvamento automático** enquanto o usuário digita.
- **Histórico de versões** do projeto, com possibilidade de voltar para uma versão anterior.
- Compilar o projeto para PDF, escolhendo o arquivo principal e o compilador.
- Visualizar o **log de erros** da compilação e baixar o PDF.

## Requisitos Não Funcionais
- **Responsividade**: digitar no editor não pode ter atraso causado pela rede.
- **Tempo de compilação**: p95 < 15 segundos para documentos de até 100 páginas.
- **Isolamento**: uma compilação não pode acessar arquivos de outros usuários, a rede interna ou o sistema do servidor.
- **Limites**: cada compilação tem tempo máximo, memória máxima e tamanho máximo de saída.
- **Escala inicial**: algumas centenas de usuários, até 20 compilações simultâneas.
- **Custo**: rodar em servidores simples, sem depender de serviços gerenciados de um provedor específico.

## Restrições
- O ambiente de compilação ocupa vários GB e demora para iniciar.
- O time é de uma pessoa; a operação precisa ser simples.

## Detalhes e Pistas de Implementação
- Edite **localmente** no navegador e salve com **debounce** (ex.: 2 segundos sem digitar) ou ao trocar de arquivo.
- Separe a API dos **workers de compilação** com uma **fila**. A API só enfileira e devolve um ID.
- Rode cada compilação em um **container efêmero** sem rede, com sistema de arquivos somente leitura (exceto a pasta de trabalho) e limites de CPU, memória e tempo.
- Mantenha um **pool de containers pré-aquecidos** para evitar o tempo de inicialização da imagem.
- Guarde arquivos binários em **object storage** e os textos no banco (ou em um repositório de versões).
- Para versionamento, compare **snapshots** periódicos com um modelo baseado em **commits** a cada salvamento.
- Cacheie o PDF pelo **hash** do conteúdo do projeto: se nada mudou, não recompile.

## Extensões / Perguntas de Reflexão (Opcional)
- Como permitir **edição colaborativa em tempo real** (duas pessoas no mesmo arquivo)? Quais algoritmos de resolução de conflito existem?
- Como dar suporte a um segundo compilador sem duplicar toda a infraestrutura?
- Como evitar que um usuário use os workers para minerar criptomoedas?
- Quando faz sentido sair da VPS para um orquestrador de containers?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  U[Navegador - Editor local] -- autosave com debounce --> API[API]
  API --> DB[(Banco - usuários, projetos, versões)]
  API --> OS[(Object Storage - arquivos e PDFs)]

  U -- compilar --> API
  API --> Q[[Fila de Compilação]]
  Q --> W[Worker de Compilação]
  W --> SB[Container Isolado - sem rede, limites de CPU/memória/tempo]
  SB -- PDF + log --> OS
  W -- status --> DB
  U -- baixar PDF --> OS
```

## Desafio

Escalar o sistema para:

* 300 usuários / 20 compilações simultâneas
* 10 mil usuários / 300 compilações simultâneas
* 200 mil usuários (semana de entrega de trabalhos de conclusão de curso)
