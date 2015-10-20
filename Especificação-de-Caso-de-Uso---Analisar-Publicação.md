#Especificação de caso de uso - Analisar publicação
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
19/10|0.1|Karine|Especificação do caso de uso 09

##Detalhamento de caso de uso caso de uso 09 - Analisar Publicação
**Descrição:**

Esse caso de uso permite ao dono do blog analisar uma proposta de publicação colaborativa.

**Ator Principal:**

Dono do Blog.

**Pré-Condições**

Para realizar esse caso de uso, é necessário que o dono do blog esteja devidamente autenticado no sistema.

**Fluxo Principal(Aceitação da publicação colaborativa):**

1. O dono do blog acessa o blog que deseja analisar as publicações.
2. O dono do blog escolhe ver as sugestões de publicações colaborativas.**(FE01)**
3. O dono do blog escolhe uma das publicações para analisar.
4. O dono do blog visualiza o conteúdo da publicação.
5. O dono do blog escolhe aceitar a publicação colaborativa.**(FA01)**
6. O caso de uso é encerrado.

**Fluxo Alternativo 01(Negação da publicação colaborativa):**

No passo 5 do fluxo principal, o Dono do blog não quer aceitar a publicação:

1. O dono do blog escolhe recusar a publicação colaborativa.
2. O sistema apresenta uma mensagem de confirmação.
3. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de Exceção 01:**

No passo 2 do Fluxo Principal, não existe propostas de publicações colaborativas:

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem.
3. O caso de uso é encerrado.


**Pós-Condições**

Um e-mail é enviado ao autor da publicação, informando se a publicação foi aceitada ou não. A página de publicações do blog é atualizada. O dono do blog é redirecionado ao painel administrativo do blog.