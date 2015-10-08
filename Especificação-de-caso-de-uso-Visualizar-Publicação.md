##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
06/10|0.1|Murilo e João|Iniciação do documento; Especificação do caso de uso 08.

#1. Detalhamento de caso de uso 08 - Visualizar Publicação
**Descrição:**

Esse caso de uso permite ao utilizador visualizar as publicações.
    
**Ator Principal:**

Utilizador do blog.

**Pré-condicões:**

Não se Aplica.


**Fluxo principal (Utilizador visualizando o corpo de um publicação):**

1. O utilizador acessa o blog que deseja visualizar publicação.
2. O utilizador seleciona a publicação que deseja visualizar.
3. O sistema apresenta o conteúdo da publicação escolhida.
4. O caso de uso é encerrado.


**Fluxo Alternativo (O redator e dono do blog visualizando publicações no painel administrativo):**

1. O utilizador é autenticado pelo sistema. **(FE01) [(RN04)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#24-regra-de-neg%C3%B3cio-04)**
2. O sistema redireciona para o painel administrativo do perfil.
3. O utilizador seleciona ir ao  painel administrativo do blog que desejar.
4. O sistema direciona para a página administrativa do blog.**(FE02)**
5. O redator ou o dono do blog seleciona listar publicações.
6. O sistema apresenta lista de publicações do blog.
7. O caso de uso é encerrado.


**Fluxos de Exceção:**

**Fluxo de Exceção 01 (FE01):**

No passo 3 do Fluxo Alternativo, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem
3. O caso de uso volta ao passo 3 do Fluxo Alternativo.

**Fluxo de Exceção 02 (FE02):**

No passo 4 do Fluxo Alternativo, o utilizador autenticado não é dono do blog e nem redator:

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem
3. O caso de uso volta ao passo 2 do Fluxo Alternativo.

**Pós-condições:**

Não se aplica. 