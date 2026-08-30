# UC01 — Orientar definição de tema e problema de pesquisa

| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Orientar definição de tema e problema de pesquisa |
| **Atores** | Principal: Estudante |
| **Sumário** | O sistema conduz o estudante, por meio de perguntas guiadas (abordagem socrática), da ideia inicial de tema — muitas vezes vaga — até um problema de pesquisa bem definido, com objetivo geral e objetivos específicos. |
| **Pré-condição** | Estudante iniciou uma nova sessão de orientação e possui ao menos uma ideia inicial de tema (mesmo que imprecisa). |
| **Pós-condição** | Problema de pesquisa e objetivos (geral e específicos) registrados no perfil/memória do estudante. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | UC04 (Consultar checklist de progresso) é atualizado ao final |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante descreve sua ideia de tema em linguagem livre. | |
| | 2. Sistema identifica lacunas (tema muito amplo, problema não claro, falta de justificativa) e formula uma pergunta direcionada. |
| 3. Estudante responde à pergunta, refinando a ideia. | |
| | 4. Sistema avalia se a resposta é suficiente; caso não seja, retorna ao passo 2 com uma nova pergunta. |
| | 5. Sistema apresenta um resumo estruturado: tema, problema de pesquisa, objetivo geral e objetivos específicos. |
| 6. Estudante confirma o resumo. Caso de uso encerrado. | |

**Fluxo Alternativo: 3a. Estudante não sabe responder à pergunta**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante indica que não sabe responder. | |
| | 2. Sistema oferece exemplos ou reformula a pergunta de forma mais simples. |
| | 3. Sistema retorna ao passo 3 do fluxo principal. |

**Fluxo Alternativo: 6a. Estudante rejeita o resumo apresentado**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante aponta o que está incorreto ou incompleto no resumo. | |
| | 2. Sistema retorna ao passo 2 do fluxo principal, focando no ponto de discordância. |

---

# UC02 — Orientar estrutura do trabalho

| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC02 |
| **Nome** | Orientar estrutura do trabalho |
| **Atores** | Principal: Estudante |
| **Sumário** | O sistema ajuda o estudante a entender o que deve conter em cada seção do TCC, com base nas normas ABNT e nas normas específicas da instituição. |
| **Pré-condição** | Tema e problema de pesquisa já definidos (UC01 concluído, idealmente). |
| **Pós-condição** | Estudante possui um roteiro claro das seções esperadas do trabalho. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | UC04 (Consultar checklist de progresso) é atualizado ao final |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante solicita orientação sobre a estrutura do trabalho. | |
| | 2. Sistema pergunta a área do curso e as normas exigidas (ABNT, normas próprias da instituição). |
| 3. Estudante informa a área do curso e as normas exigidas. | |
| | 4. Sistema apresenta o esqueleto esperado de seções (introdução, referencial teórico, metodologia, resultados, conclusão etc.). |
| | 5. Sistema explica, seção por seção, o propósito e o conteúdo esperado, citando a norma de origem. |
| 6. Estudante marca quais seções pretende iniciar. Caso de uso encerrado. | |

**Fluxo de Exceção: Normas da instituição não encontradas na base de conhecimento**

| Ações do Ator | Ações do Sistema |
|---|---|
| | 1. Sistema não encontra, na base indexada, normas correspondentes à instituição informada. |
| | 2. Sistema informa que não possui essa informação na base e sugere que o estudante consulte o manual oficial da instituição. |

---

# UC03 — Revisar texto escrito pelo estudante

| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Revisar texto escrito pelo estudante |
| **Atores** | Principal: Estudante |
| **Sumário** | O estudante cola um trecho do texto já escrito e o sistema devolve comentários e perguntas apontando problemas de estrutura, argumentação, clareza e conformidade com as normas, sem reescrever o conteúdo. O sistema nunca reescreve o trecho integralmente por conta do estudante; no máximo, exemplifica o tipo de problema com um exemplo genérico não relacionado ao conteúdo do estudante. |
| **Pré-condição** | Estudante possui um trecho de texto já redigido. |
| **Pós-condição** | Estudante recebe feedback estruturado sem que o sistema tenha gerado texto substitutivo. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | UC04 (Consultar checklist de progresso) é atualizado ao final |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante cola o trecho de texto no chat e indica a seção correspondente (ex.: introdução). | |
| | 2. Sistema recupera as normas e critérios relevantes ao trecho enviado. |
| | 3. Sistema analisa o texto quanto a estrutura, argumentação, clareza, coerência com os objetivos e formalidade acadêmica. |
| | 4. Sistema apresenta comentários organizados por categoria, formulados como perguntas ou apontamentos. |
| 5. Estudante reformula o texto com base no feedback. | |
| 6. Estudante submete a nova versão para nova rodada de revisão. Caso de uso encerrado quando o estudante decide não revisar mais. | |

**Fluxo Alternativo: 2a. Texto muito curto ou fora de contexto**

| Ações do Ator | Ações do Sistema |
|---|---|
| | 1. Sistema identifica que o texto enviado é insuficiente para uma análise consistente. |
| | 2. Sistema solicita mais informações (ex.: qual é o objetivo da seção). |
| | 3. Sistema retorna ao passo 1 do fluxo principal. |

**Fluxo Alternativo: 4a. Estudante discorda de um apontamento**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante questiona um apontamento feito pelo sistema. | |
| | 2. Sistema explica o raciocínio por trás do comentário, citando a norma ou critério utilizado. |

---

# UC04 — Consultar checklist de progresso

| Especificação de caso de uso | |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Consultar checklist de progresso |
| **Atores** | Principal: Estudante |
| **Sumário** | O sistema mantém e exibe o progresso do estudante ao longo das etapas do TCC, com base no histórico de interações registrado. |
| **Pré-condição** | Estudante já interagiu ao menos uma vez com UC01, UC02 ou UC03. |
| **Pós-condição** | Estudante tem visão clara do que já foi feito e do que falta fazer. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Estudante solicita ver seu progresso. | |
| | 2. Sistema consulta o histórico do estudante e monta o checklist (etapas concluídas, em andamento e pendentes). |
| | 3. Sistema apresenta o checklist e sugere qual deveria ser o próximo passo. Caso de uso encerrado. |

**Fluxo de Exceção: Estudante sem histórico de interações**

| Ações do Ator | Ações do Sistema |
|---|---|
| | 1. Sistema verifica que não há registros de interação anteriores. |
| | 2. Sistema informa que ainda não há progresso registrado e sugere iniciar por UC01 (Orientar definição de tema). |
