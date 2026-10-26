# Definição da demanda

## O problema ou oportunidade percebida

Alunos em fase de elaboração de TCC frequentemente encontram dificuldades recorrentes:

- dúvidas sobre estrutura e normas (ABNT);
- incerteza sobre como redigir seções específicas (introdução, justificativa, metodologia, referencial teórico);
- dificuldade em localizar rapidamente uma orientação específica dentro de manuais e normas extensas;
- disponibilidade limitada de orientadores para tirar dúvidas pontuais e recorrentes fora dos horários de atendimento.

Ao mesmo tempo, boa parte dessas dúvidas é repetitiva e poderia ser respondida de forma consistente a partir de material já existente (manual de TCC da instituição, normas ABNT, guias de metodologia), caso esse material estivesse disponível de forma consultável, contextualizada e conversacional.

## Razão / Justificativa para a demanda

- Reduzir a sobrecarga de dúvidas repetitivas direcionadas a orientadores e coordenação de curso;
- Oferecer aos alunos uma fonte de consulta disponível a qualquer momento, com respostas fundamentadas em documentos oficiais (e não apenas no conhecimento genérico de um LLM);
- Padronizar as orientações fornecidas aos alunos, reduzindo divergências entre orientadores quanto a normas e estrutura;
- Explorar, na prática, uma arquitetura de RAG + LLM via API — tema atual e relevante para a formação dos alunos do grupo.

## Clientes, usuários e demais envolvidos/impactados

| Papel | Descrição |
|---|---|
| **Cliente** | Coordenação de curso / instituição de ensino, interessada em padronizar e escalar a orientação de TCC. |
| **Usuário final (aluno)** | Alunos em fase de elaboração de TCC, que consultam o sistema para tirar dúvidas. |
| **Usuário administrador** | Coordenação/equipe responsável por manter a base documental (upload, atualização e remoção de documentos usados no RAG). |
| **Orientadores** | Impactados indiretamente: menor volume de dúvidas repetitivas, podendo focar em orientação de conteúdo específico do trabalho de cada aluno. |
| **Equipe de desenvolvimento** | Grupo de alunos responsável pela construção, manutenção e evolução do sistema durante a disciplina. |

## Principais etapas para construir o produto

1. Definição de arquitetura e levantamento de requisitos (esta entrega);
2. Elaboração/curadoria da base documental de orientação de TCC utilizada pelo RAG;
3. Construção do back-end (API REST) e integração com o LLM via API e o mecanismo de RAG;
4. Construção do front-end (interface de chat, histórico, área administrativa de documentos);
5. Configuração da esteira de CI/CD;
6. Deploy em ambiente de nuvem (AWS);
7. Implementação de testes automatizados;
8. Testes de aceitação, ajustes finais e apresentação do projeto.

## Critérios de qualidade do produto

- **Confiabilidade das respostas:** respostas devem ser fundamentadas nos documentos da base (RAG), citando a fonte, minimizando alucinações do LLM;
- **Disponibilidade:** sistema acessível via web, hospedado em nuvem;
- **Usabilidade:** interface de chat simples e objetiva, acessível a usuários sem conhecimento técnico;
- **Manutenibilidade:** base documental do RAG deve ser atualizável sem necessidade de alterar código (upload/gestão via interface administrativa);
- **Segurança:** autenticação de usuários e proteção de dados pessoais/histórico de conversas;
- **Testabilidade:** cobertura de testes automatizados para os principais fluxos (consulta RAG, chamada ao LLM, autenticação).

---

Próximo: [Requisitos do produto](Requisitos-do-Produto)
