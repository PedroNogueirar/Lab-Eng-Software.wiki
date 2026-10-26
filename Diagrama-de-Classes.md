# Diagrama de classes

O diagrama apresenta a arquitetura de classes de todo o sistema, detalhando os componentes internos acionados a partir das interações dos dois atores.

<img width="1651" height="913" alt="image" src="https://github.com/user-attachments/assets/1f8587b7-80bb-4e67-a05b-e6b17cde2829" />

## Orquestração da conversa

A classe **SistemaTCChat** é o orquestrador central: recebe a pergunta/texto enviado pelo **Estudante**, monta o contexto de resposta e cria cada **Interacao** (pergunta, resposta e data/hora). Para isso, compõe quatro colaboradores internos:

| Colaborador | Responsabilidade |
|---|---|
| **RecuperadorDocumentos** | Busca os *chunks* mais relevantes na base vetorial (RAG) em tempo de resposta. |
| **Reranker** | Reordena esses trechos por relevância antes de compor o contexto. |
| **GerenciadorHistorico** | Mantém e resgata o histórico de conversas do usuário. |
| **ClienteLLM** | Chama o modelo de linguagem via API e obtém a resposta final. |

## Gestão da base documental

A gestão da base documental é separada em dois lados:

- O **GerenciadorDocumentos** cuida do lado administrativo — construção da base, divisão dos documentos em **Chunks** e remoção de duplicatas — a partir dos **Documentos** enviados e removidos pelo **Administrador**. Ele é o único responsável por eles: um Documento e seus Chunks deixam de existir se removidos do GerenciadorDocumentos.
- O **RecuperadorDocumentos** consulta essa mesma base para atender às buscas feitas pelo SistemaTCChat durante uma conversa, sem manter documentos próprios.

## Memória de conversas

O **GerenciadorHistorico** depende do **LimpadorHistorico** (validação e remoção de duplicatas) e do **PurificadorHistorico** (aplicação de limites de retenção) para manter sua própria memória de conversas consistente — uma estrutura interna, independente do registro de **Interações** mantido pelo SistemaTCChat.

## Feedback e qualidade

O **Estudante** pode registrar um **Feedback** (avaliação e comentário) associado a uma Interação específica. O **AvaliadorQualidade** realiza avaliações periódicas e offline sobre amostras de Interações já registradas — por isso aparece ligado a Interacao por uma relação de dependência, e não como um colaborador acionado a cada resposta.

## Classes, atributos e métodos

| Classe | Atributos | Métodos |
|---|---|---|
| Estudante | `nome: string`, `email: string` | `enviarTexto(): void`, `registrarFeedback(): void` |
| Administrador | `nome: string`, `email: string` | `enviarDocumento(): void`, `removerDocumento(): void` |
| SistemaTCChat | `logFile: string` | `responderPergunta(estudante, pergunta): string`, `registrarInteracao(estudante, pergunta, resposta): Interacao`, `registrarFeedback(estudante, interacao, avaliacao): Feedback` |
| Reranker | `modelo: string`, `topN: int` | `reordenarContexto(consulta, chunks: Chunk[]): Chunk[]` |
| ClienteLLM | `apiKey: string`, `modelo: string` | `gerarResposta(prompt: string): string` |
| GerenciadorHistorico | `limiteMemorias: int` | `montarContextoMemoria(estudante, k: int): string` |
| LimpadorHistorico | `limiarSimilaridade: float` | `validar(texto): bool`, `removerDuplicatas(itens: List): List` |
| PurificadorHistorico | `maxMemorias: int` | `aplicarLimite(itens: List): List` |
| RecuperadorDocumentos | — | `buscarChunksRelevantes(consulta, k: int): Chunk[]` |
| GerenciadorDocumentos | `persistDir: string` | `inicializar(): void`, `construirBase(): void`, `dividirEmChunks(documento): Chunk[]`, `removerDuplicatas(documentos): Documento[]` |
| Documento | `titulo: string`, `caminho: string`, `dataUpload: datetime` | — |
| Chunk | `conteudo: string`, `vetor: Embedding` | — |
| Interacao | `pergunta: string`, `resposta: string`, `timestamp: datetime` | — |
| Feedback | `avaliacao: int`, `comentario: string` | — |
| AvaliadorQualidade | — | `avaliarAmostras(interacoes: Interacao[], k: int, limiar: float): RelatorioAvaliacao` |

---
Anterior: [Casos de uso](Casos-de-Uso) · Próximo: [Diagramas de sequência](Diagramas-de-Sequencia)
