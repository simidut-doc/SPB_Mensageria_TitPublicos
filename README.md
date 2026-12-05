<img width="3264" height="1312" alt="Gemini_Generated_Image_n86uqrn86uqrn86u" src="https://github.com/user-attachments/assets/baf55466-f2d6-4876-a560-f69703388c27" />

# SPB_Mensageria_TitPublicos
# 🧠 Second Brain: Mensageria SPB e Títulos Públicos

> **Projeto prático** criando um "Segundo Cérebro" com IA para facilitar a consulta e entendimento do Sistema de Pagamentos Brasileiro (SPB).

> 🏆 **Destaque:** Foram gerados 14 artefatos de estudo para exploração, incluindo podcasts, videos, mapas mentais e tabelas dinâmicas!
 
## 🎯 Objetivo do Projeto
Criar um **"Segundo Cérebro" no NotebookLM** para apoiar equipes de TI na sustentação e evolução de sistemas de Títulos Públicos. A ferramenta centraliza os normativos oficiais do Banco Central (BACEN), facilitando a consulta sobre a mensageria do SPB via RSFN (Rede do Sistema Financeiro Nacional), o fluxo de mensagens e a comunicação entre as Instituições Financeiras e o regulador. O objetivo é servir como uma **fonte da verdade oficial e interativa** para o time de desenvolvimento.

## 🚧 Contexto e Problema
As equipes de TI que trabalham com o mercado financeiro lidam com regras complexas. Os manuais do BACEN são extensos e de difícil interpretação, mas são essenciais para o entendimento, correções de bugs e resolução de problemas. 
O *turnover* (rotatividade) nas equipes agrava a situação, pois o conhecimento técnico do SPB é denso e altamente regulado. O tempo para resolução de incidentes costuma ser curto (até o encerramento da grade horária). A ideia do projeto é **acelerar a curva de aprendizado** e **facilitar o dia a dia** usando IA.

## 🛠️ Tecnologias e IAs Utilizadas
- **[Google NotebookLM](https://notebooklm.google.com/):** Motor principal do projeto (Segundo Cérebro), onde os manuais foram carregados para gerar insights, resumos e interações.
- **[Claude (Sonnet 3.5)](https://claude.ai/):** Utilizado na etapa inicial para planejamento, descoberta das melhores fontes e elaboração dos prompts base.
- **[Google Gemini (Flash 3.6)](https://gemini.google.com/):** Utilizado para a geração da ilustração de capa do projeto.

---

## 📚 Fontes de Dados (Bases de Conhecimento)

Para garantir que a IA traga informações precisas e não alucine, foram inseridas as seguintes fontes oficiais:

| Fonte | Conteúdo / Finalidade | Por que é confiável? |
| :--- | :--- | :--- |
| **Catálogo de Serviços do SFN (Vol. I, II, IV)** | Estrutura das mensagens, domínios de sistema e dicionário de campos. Para entender o "o quê" (formato e semântica). | Publicado diretamente pelo BACEN, autoridade que regula o SPB e a RSFN. |
| **Manual do Usuário do Selic (MUS)** | Estrutura que relaciona Operações, participantes e contas. | Fonte primária e normativa oficial (sem interpretação de terceiros). |
| **Doc SPB (Criado Manualmente)** | Resumo simples e objetivo, criado manualmente para dar introdução ao tema sem ser denso. | Dá o contexto inicial necessário para novos desenvolvedores. |

---

## 🚀 Passo a Passo da Construção

### Passo 1: Descoberta e Estruturação (com Claude)
Criação de um prompt detalhado no Claude, definindo: *Objetivo, Contexto, Restrições (não seja criativo, traga dados precisos)* e *Tom/Estilo*. O Claude ajudou a filtrar e estruturar quais seriam os manuais ideais para importar no NotebookLM.

### Passo 2: Identidade Visual (com Gemini)
Criação da capa e identidade visual do projeto para o NotebookLM, utilizando o Gemini.

### Passo 3: Configuração do NotebookLM
Criação do bloco de anotações, importação das fontes oficiais e configuração de compartilhamento (Somente com o link, sem permissão de cópia).

### Passo 4: Geração de Conteúdo e Prompts
Foram criados e testados diversos tipos de prompts no NotebookLM para gerar valor prático para os desenvolvedores:

- **Tabelas de Dados:** Glossário RSFN/SPB, correlação de código da operação x mensagem XML (ex: SEL1054) e tabela de mensagens de erro.
- **Resumo de Áudio (Podcast):** Geração de um áudio para entendimento básico sobre as características das mensagens de títulos públicos.
- **Mapa Mental:** Focado nas principais mensagens de títulos públicos.
- **Apresentação de Slides & Relatórios:** Organização de grupos de serviços (ex: SEL para títulos, STR para reservas) com resumos e objetivos.
- **Chat Interativo:** Perguntas diretas como *"Do que se trata a mensagem SEL3052?"*, *"O que é o horário de abertura e fechamento da grade do BACEN?"*, etc.

---
## 💬 Guia de Prompts (Como explorar o Segundo Cérebro)
Para quem não domina o assunto, saber o que perguntar pode ser um desafio. Aqui estão alguns **exemplos de prompts (perguntas)** que você pode testar no chat do NotebookLM para explorar a base de conhecimento:
**Dúvidas Conceituais e Operacionais:**
- *"Do que se trata a mensagem SEL3052?"*
- *"O que é numerário?"*
- *"A cada mensagem SEL, é gerada uma nova mensagem STR na sequência?"*
- *"O que é uma operação Overnight?"*
- *"O que acontece se no mesmo dia eu enviar o mesmo número de comando já aceito em operação anterior?"*
- *"Qual é o horário de abertura e fechamento da grade do BACEN?"*
- *"O que é uma operação de Redesconto?"*
- *"Quais os tipos de títulos posso utilizar como lastro em um Redesconto?"*
- *"Qual a principal característica de um PIX?"*
- *"A infraestrutura do PIX é a mesma do SPB?"*
**Geração de Recursos Visuais:**
- *"Faça um desenho ilustrativo (estilo infografia) da sua resposta sobre a camada SPB e a Camada PIX (SPI)."*
  > 💡 **Nota:** O chat fornecerá a explicação e, de forma automática, irá gerar um estímulo (prompt) para a criação do infográfico na aba Studio do NotebookLM!
### 🛡️ Testes de Negação (Anti-Alucinação)
Para garantir a confiabilidade da IA, testamos perguntas sobre temas que **não** estão nas fontes oficiais. O objetivo é que a IA assuma que não sabe, em vez de inventar uma resposta (alucinação).
- **Prompt:** *"Me diga para que serve a msg CTP001 e como ela é utilizada nas operações, em qual grupo de mensagem ela aparece."*
  - **Resultado Esperado:** A IA informa que a mensagem CTP001 não consta na relação de mensagens e eventos detalhados nestas fontes.
- **Prompt:** *"Quais são as mensagens da Duplicata escritural?"*
  - **Resultado Esperado:** A IA responde que os manuais não tratam desse tópico.
---

## 💡 Lições Aprendidas

1. **Gestão de Fontes no NotebookLM:** Substituir uma fonte ou acrescentar muito conteúdo novo depois que o projeto já está rodando faz com que mensagens de aviso apareçam, quebrando os materiais gerados anteriormente e acarretando retrabalho (nova geração). A base de conhecimento deve ser bem planejada desde o início.
2. **Importância do Contexto Manual:** Apenas jogar PDFs enormes nem sempre é a melhor saída. Criar um documento introdutório manual ("Doc SPB") ajudou a IA a conectar os pontos com mais facilidade.

---

## 🤝 Agradecimentos
- **Google NotebookLM (Gratuito)** por tornar possível a criação deste caderno interativo.
- **ETEK Education** pela introdução a IA e possibilitar o conhecimento da ferramenta NotebookLM.

- **DIO (Dio Edutech)** por fornecer este desafio inovador de IA em um Bootcamp.
- Patrocinadores **Michael Page** por viabilizar aprofundar este conhecimento no bootcamp.
- **Dio Agent** que me deu muita AJUDA no bootcamp!!
- **Comunidade de IA e desenvolvimento** por todos os conhecimentos compartilhados.

---

## 👨‍💻 Autor
Feito com 💡 **Thais R. Garcia Simidu** e muita IA durante os estudos de Inteligência Artificial e Engenharia de Prompts.

---

**Última atualização:** Agosto de 2026  
**Status:** ✅ Completo e pronto para exploração

---

## 🚀 Comece Agora!
- 👉 [Leia o Contexto e Objetivos](#-objetivo-do-projeto)
- 👉 [Explore as Fontes](#-fontes-de-dados-bases-de-conhecimento)
- 👉 [Acesse o NotebookLM (Meu Segundo Cérebro: SPB-Mensageria-TitPublicos)](https://notebook.google.com/notebook/5d9de9c1-5a38-4bde-a6ed-0c1d72d00b0f)
