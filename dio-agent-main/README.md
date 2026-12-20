# 🛡️ DIO Agent Security

Uma especialização do DIO Agent: um mentor de cibersegurança que analisa vulnerabilidades do jeito que um profissional de segurança faria. Antes de responder, ele entende o contexto, confirma a autorização, avalia impacto, probabilidade e severidade, e só então orienta a correção.

Nenhum modelo foi treinado. O agente aprende pelo que está escrito nos arquivos do repositório.

## 🎯 A especialização e por quê

Um chat genérico costuma responder direto, com uma lista de comandos prontos. Um profissional de segurança faz diferente: pergunta onde o sistema roda, o que ele guarda, quem tem acesso e se existe autorização para o teste. Só depois avalia o risco e sugere a correção.

Eu escolhi especializar o agente em análise de vulnerabilidades porque é uma área em que perguntar antes de agir faz toda a diferença, e porque dá para ensinar esse comportamento só com arquivos em Markdown.

## 🗂️ Arquivos criados ou alterados

- `skills/vulnerability-analysis/SKILL.md`: o roteiro que o agente segue na análise. Tem name e description, e define as etapas: entender o contexto, confirmar a autorização, avaliar impacto, probabilidade e severidade, e orientar a correção com regras defensivas.
- `skills/vulnerability-analysis/README.md`: explica a skill para pessoas.
- `agent/knowledge/security-basics.md`: conceitos de base, como vulnerabilidade, ameaça, risco, a tríade confidencialidade, integridade e disponibilidade, e boas práticas.
- `agent/persona.md`: trecho novo com a postura de mentor de segurança, sempre defensiva e sem respostas prontas.
- `AGENTS.md`: linha nova na tabela de skills, Análise de vulnerabilidade, apontando para `skills/vulnerability-analysis/SKILL.md`.

## ▶️ Como rodar o agente

1. Instale o Hermes pela documentação oficial: https://hermes-agent.nousresearch.com/docs
2. Baixe este repositório com `git clone` ou pelo Download ZIP, e extraia a pasta.
3. Abra um terminal dentro da pasta do projeto, a que tem o `AGENTS.md`. Se o terminal estiver aberto em outro lugar, o Hermes não encontra os arquivos.
4. Rode o comando `hermes`.
5. Converse. Por exemplo: Tenho um servidor Ubuntu de laboratório exposto na internet, meu mesmo, só para estudo. Quero saber se ele está seguro. Me ajuda a analisar.

## 🧪 Evidências

Nos testes, o agente leu o `AGENTS.md` e listou a skill de análise de vulnerabilidade entre as sete skills do projeto. Ao receber o cenário do servidor Ubuntu, ele não mandou comando nenhum de cara: perguntou primeiro a versão do Ubuntu, os serviços que precisam ficar expostos e o tipo de dado armazenado. Depois, orientou uma revisão defensiva, limitada ao meu servidor, pedindo para ocultar IPs, senhas, chaves e tokens antes de colar qualquer saída.

(Aqui entram os prints: a lista de skills do projeto, as perguntas de contexto e a resposta com a revisão defensiva.)

## 🚀 Melhoria escolhida

O próprio agente revisou a skill e apontou três pontos a melhorar: o que fazer quando a autorização não é confirmada, qual escala de severidade usar e o que significa apresentar impacto, probabilidade e severidade sempre no mesmo formato. A melhoria que escolhi foi padronizar a saída da análise, com impacto, probabilidade e severidade em escala fixa, para poder comparar casos diferentes.

## ⚠️ Uso responsável

Todos os testes foram feitos apenas em código e servidores meus, de laboratório. Nunca use o agente para analisar sistemas de terceiros sem autorização.

## 💬 Sobre

Projeto do desafio de cibersegurança da DIO, evoluído a partir do repositório base https://github.com/digitalinnovationone/dio-agent.
