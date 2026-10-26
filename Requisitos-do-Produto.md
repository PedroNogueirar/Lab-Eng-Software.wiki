# Requisitos do produto

Os requisitos foram classificados em **Funcionais [RF]** e **Não Funcionais [RNF]**, priorizados em três níveis (Alta, Média, Baixa) e organizados no backlog do produto (GitHub Projects).

## Requisitos Funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF01 | O sistema deve permitir que o usuário se autentique (login/senha ou SSO institucional). | 🔴 Alta |
| RF02 | O sistema deve permitir que o usuário envie uma pergunta em linguagem natural em uma interface de chat. | 🔴 Alta |
| RF03 | O sistema deve recuperar (via RAG) os trechos mais relevantes da base documental para responder à pergunta do usuário. | 🔴 Alta |
| RF04 | O sistema deve gerar a resposta final utilizando um LLM consumido via API (OpenAI), com base no contexto recuperado. | 🔴 Alta |
| RF05 | O sistema deve exibir, junto à resposta, a(s) fonte(s) do documento utilizado. | 🔴 Alta |
| RF06 | O sistema deve manter o histórico de conversas por usuário. | 🟡 Média |
| RF07 | O sistema deve permitir que o usuário inicie uma nova conversa. | 🟡 Média |
| RF08 | O sistema deve permitir que o administrador faça upload de novos documentos para a base de conhecimento (RAG). | 🔴 Alta |
| RF09 | O sistema deve permitir que o administrador remova documentos da base de conhecimento. | 🟡 Média |
| RF10 | O sistema deve reprocessar (reindexar) a base vetorial após alteração dos documentos. | 🔴 Alta |
| RF11 | O sistema deve permitir que o usuário avalie a resposta recebida (feedback útil/não útil). | 🟢 Baixa |
| RF12 | O sistema deve registrar logs de uso (perguntas, respostas, metadados) para fins de auditoria e melhoria contínua. | 🟡 Média |
| RF13 | O sistema deve expor uma API REST consumível pelo front-end (e por integrações futuras). | 🔴 Alta |

## Requisitos Não Funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RNF01 | O sistema deve ser hospedado em serviço de computação em nuvem (AWS). | 🔴 Alta |
| RNF02 | O código-fonte deve ser versionado e organizado em repositório GitHub. | 🔴 Alta |
| RNF03 | O projeto deve possuir esteira de Integração Contínua e Entrega Contínua (CI/CD). | 🔴 Alta |
| RNF04 | O sistema deve responder à maioria das consultas em tempo aceitável para uso conversacional (meta inicial: até ~10s). | 🟡 Média |
| RNF05 | As credenciais e chaves de API (ex.: chave da OpenAI) devem ser armazenadas de forma segura (variáveis de ambiente/secrets), nunca em código versionado. | 🔴 Alta |
| RNF06 | O sistema deve possuir casos de teste automatizados cobrindo os principais fluxos. | 🔴 Alta |
| RNF07 | A interface deve ser responsiva, funcionando em desktop e dispositivos móveis. | 🟡 Média |
| RNF08 | O sistema deve ser modularizado, permitindo a substituição futura do provedor de LLM ou do mecanismo de RAG com baixo acoplamento. | 🟡 Média |
| RNF09 | Dados pessoais e histórico de conversas devem ser tratados em conformidade com boas práticas de privacidade (LGPD). | 🟡 Média |

## Backlog do produto

Todos os requisitos acima (RF e RNF) foram adicionados ao backlog do produto como *itens* (user stories/tarefas), priorizados conforme a coluna "Prioridade" e organizados por sprint/entrega no quadro de gestão do projeto (GitHub Projects/Issues), vinculado ao repositório do grupo:

**Repositório:** [github.com/PedroNogueirar/Lab-Eng-Software](https://github.com/PedroNogueirar/Lab-Eng-Software)

> *Link do quadro/Issues específico: a incluir pela equipe assim que o board for criado no repositório.*

---
Anterior: [Definição da demanda](Definicao-da-Demanda) ·Próximo: [Wireframes](Wireframes)
