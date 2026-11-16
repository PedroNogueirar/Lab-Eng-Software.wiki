# Casos de uso

Esta página e as duas seguintes ([Diagrama de classes](Diagrama-de-Classes) e [Diagramas de sequência](Diagramas-de-Sequencia)) reúnem a modelagem "leve" do sistema: visão funcional, visão estrutural/domínio e visão comportamental dos principais fluxos.

## Diagrama de casos de uso

O sistema tem dois perfis de usuário (**Estudante** e **Administrador/Coordenação**). Os três casos de uso centrais — **UC01**, **UC03** e **UC04** — são detalhados abaixo.

![Diagrama de Casos de Uso](images/diagrama-casos-de-uso.png)

| ID | Caso de uso | Ator | Relação |
|---|---|---|---|
| UC01 | Solicitar apoio na elaboração do TCC | Estudante | — |
| UC02 | Visualizar histórico de conversas | Estudante | — |
| UC03 | Avaliar/dar feedback sobre a resposta | Estudante | «extend» UC01 e UC02 |
| UC04 | Gerenciar documentos-base (upload / remoção) | Administrador | «include» UC05 |
| UC05 | Reprocessar base vetorial (RAG) | — | incluído por UC04 |
| UC06 | Consultar logs de uso | Administrador | — |

Juntos, UC01, UC02 e UC04 cobrem o ciclo essencial do sistema: a manutenção da base de conhecimento pelo administrador, a interação do estudante e a avaliação da qualidade da resposta gerada.

---

## UC01 — Solicitar apoio na elaboração do TCC

| Campo | Descrição |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Solicitar apoio na elaboração do TCC |
| **Atores** | Principal: Estudante |
| **Sumário** | O estudante envia, em linguagem livre, qualquer tipo de interação com o sistema durante a elaboração do TCC — um pedido de ajuda para definir tema e problema de pesquisa, uma dúvida conceitual ou metodológica, um pedido de orientação sobre a estrutura do trabalho, ou um trecho de texto já escrito para revisão — e o sistema responde de forma adequada ao tipo de solicitação identificado. Quando a solicitação envolve um trecho de texto do estudante, o sistema devolve comentários e perguntas apontando problemas de estrutura, argumentação, clareza e conformidade com as normas, **sem reescrever o conteúdo**; no máximo, exemplifica o tipo de problema com um exemplo genérico não relacionado ao conteúdo do estudante. Este caso de uso generaliza: orientar definição de tema, estruturar problema de pesquisa, definir estrutura do trabalho, revisar texto escrito pelo estudante e qualquer outra interação do estudante com o sistema visando orientação sobre o TCC. |
| **Pré-condição** | Estudante possui uma dúvida, pergunta, pedido de orientação ou trecho de texto para enviar no chat. |
| **Pós-condição** | Estudante recebe uma resposta ou feedback estruturado adequado ao tipo de solicitação enviada, sem que o sistema tenha gerado texto substitutivo quando a solicitação envolvia revisão. |
| **Pontos de inclusão** | — |
| **Pontos de extensão** | UC03 (Avaliar/dar feedback sobre a resposta) é atualizado ao final |

### Fluxo principal

| # | Ator | Sistema |
|---|---|---|
| 1 | Estudante envia uma mensagem no chat — um pedido de ajuda para definir tema/problema de pesquisa, uma dúvida, um pedido de orientação ou um trecho de texto — indicando, quando pertinente, a seção ou o contexto correspondente (ex.: introdução, metodologia). | |
| 2 | | Recupera o histórico recente da conversa e classifica o tipo de solicitação (definição de tema/problema de pesquisa, dúvida conceitual/metodológica, orientação estrutural ou revisão de texto). |
| 3 | | Busca as normas, critérios e trechos de conteúdo relevantes à solicitação (busca vetorial + reranking). |
| 4 | | Monta o prompt considerando o tipo de solicitação identificado, aplicando a restrição de não reescrever texto do estudante quando aplicável. |
| 5 | | Gera e apresenta a resposta: orientações e perguntas norteadoras para definição de tema, explicação direta para dúvidas gerais, sugestões de estrutura para pedidos de orientação, ou comentários organizados por categoria (formulados como perguntas ou apontamentos) no caso de revisão de texto. |
| 6 | | Registra a interação no histórico do estudante. |
| 7 | Estudante prossegue a conversa, refina a pergunta ou envia uma nova versão do texto com base na resposta recebida. | |
| 8 | Estudante submete nova solicitação, dando início a uma nova rodada de interação. Caso de uso encerrado quando o estudante decide não continuar. | |

### Fluxo alternativo 2a — Mensagem insuficiente ou fora de contexto

1. Sistema identifica que a mensagem enviada é insuficiente ou ambígua para uma resposta consistente.
2. Sistema solicita mais informações (ex.: qual é o objetivo da seção, área de interesse do tema, ou maior detalhamento da dúvida).
3. Sistema retorna ao passo 1 do fluxo principal.

### Fluxo alternativo 5a — Solicitação envolve revisão de texto

1. Sistema identifica que a solicitação inclui um trecho de texto do estudante para revisão.
2. Sistema nunca reescreve o trecho integralmente por conta do estudante; no máximo, exemplifica o tipo de problema com um exemplo genérico não relacionado ao conteúdo do estudante.
3. Sistema retorna ao passo 5 do fluxo principal.

---

## UC02 — Visualizar histórico de conversas

| Campo | Descrição |
|---|---|
| **Identificador** | UC02 |
| **Nome** | Visualizar histórico de conversas |
| **Atores** | Principal: Estudante |
| **Sumário** | O estudante consulta as conversas anteriores mantidas pelo sistema, seleciona uma delas e visualiza suas interações (perguntas, respostas, fontes utilizadas e data/hora), podendo, a partir dela, retomar a conversa ou avaliar uma resposta já recebida. |
| **Pré-condição** | Estudante autenticado no sistema. |
| **Pós-condição** | Conversa selecionada exibida ao estudante, sem alteração do histórico registrado. |
| **Pontos de inclusão** | — |
| **Pontos de extensão** | UC03 (Avaliar/dar feedback sobre a resposta) pode ser acionado a partir de qualquer resposta exibida |

### Fluxo principal

| # | Ator | Sistema |
|---|---|---|
| 1 | Estudante acessa a área de histórico de conversas (painel lateral da tela de chat). | |
| 2 | | Recupera as conversas registradas do estudante, ordenadas da mais recente para a mais antiga. |
| 3 | | Exibe a lista de conversas, com a primeira pergunta e a data/hora de cada uma. |
| 4 | Estudante seleciona uma conversa da lista. | |
| 5 | | Recupera as interações da conversa selecionada (perguntas, respostas, fontes e data/hora), juntamente com as avaliações já registradas. |
| 6 | | Exibe a conversa em ordem cronológica. |
| 7 | Estudante consulta o conteúdo da conversa. Caso de uso encerrado. | |

### Fluxo alternativo 2a — Estudante não possui conversas registradas

1. Sistema identifica que não há conversas registradas para o estudante.
2. Sistema informa que o histórico está vazio e oferece a opção de iniciar uma nova conversa. Caso de uso encerrado.

### Fluxo alternativo 7a — Estudante retoma a conversa selecionada

| # | Ator | Sistema |
|---|---|---|
| 1 | Estudante envia uma nova mensagem na conversa exibida. | |
| 2 | | Dá continuidade à conversa conforme o fluxo de UC01, registrando a nova interação no mesmo histórico. Caso de uso encerrado. |

---

## UC04 — Gerenciar documentos-base (upload / remoção)

| Campo | Descrição |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Gerenciar documentos-base (upload / remoção) |
| **Atores** | Principal: Administrador/Coordenação |
| **Sumário** | O sistema permite que o administrador envie novos documentos para compor a base de conhecimento do RAG, ou remova documentos existentes, mantendo a base atualizada e coerente com o material institucional vigente. |
| **Pré-condição** | Administrador autenticado com permissão de gestão de documentos. |
| **Pós-condição** | Documento adicionado ou removido da base; reprocessamento da base vetorial disparado. |
| **Pontos de inclusão** | UC05 (Reprocessar base vetorial) é executado ao final de qualquer alteração |
| **Pontos de extensão** | — |

### Fluxo principal (upload de novo documento)

| # | Ator | Sistema |
|---|---|---|
| 1 | Administrador acessa a área de administração de documentos. | |
| 2 | | Exibe a lista atual de documentos da base, com o status de cada um. |
| 3 | Administrador seleciona um novo arquivo e confirma o envio. | |
| 4 | | Valida o formato do arquivo (PDF, DOCX etc.) e o tamanho. |
| 5 | | Armazena o arquivo e registra o documento com status "pendente". |
| 6 | | Inclui UC05 (Reprocessar base vetorial). |
| 7 | | Atualiza o status do documento para "indexado" ao concluir. Caso de uso encerrado. |

### Fluxo alternativo 4a — Formato de arquivo não suportado

1. Sistema identifica que o arquivo não está em um formato aceito.
2. Sistema rejeita o envio e informa os formatos suportados.

### Fluxo alternativo — Remoção de documento existente

| # | Ator | Sistema |
|---|---|---|
| 1 | Administrador seleciona um documento existente na lista e solicita a remoção. | |
| 2 | | Solicita confirmação. |
| 3 | Administrador confirma. | |
| 4 | | Remove o documento e os chunks vetoriais associados a ele. |
| 5 | | Inclui UC05 (Reprocessar base vetorial). Caso de uso encerrado. |

---
Anterior: [Wireframes](Wireframes) · Próximo: [Diagrama de classes](Diagrama-de-Classes)
