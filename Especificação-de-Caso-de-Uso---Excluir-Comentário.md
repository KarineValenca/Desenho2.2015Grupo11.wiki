#Especificação de caso de uso - Excluir comentário
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
27/10|0.1|Karine|Iniciação do documento; Especificação do caso de uso 19.

##Detalhamento de caso de uso caso de uso 19 - Excluir Comentário

**Descrição:**

Esse caso de uso permite ao utilizador excluir comentários das publicações.

**Ator Principal:**

Utilizador.

**Pré-Condições:**

Para realizar esse caso de uso é necessário que o utilizador esteja autenticado no sistema.

**Fluxo Principal: (Exclusão do comentário pelo utilizador)**

1. O utilizador acessa o blog que deseja excluir o comentário.
2. O utilizador acessa a publicação onde está seu comentário.
3. O utilizador escolhe a opção excluir comentário no comentário que criou.
4. O sistema apresenta uma mensagem para confirmar a ação de exclusão.
5. O utilizador confirma a opção de excluir comentário.
6. O caso de uso é encerrado.


**Fluxo Alternativo 1: (Exclusão do comentário pelo dono do blog)**

1. O dono do blog acessa o painel do blog que deseja excluir algum comentário.
2. O dono do blog escolhe a opção de listar todos os comentários do blog.
3. O sistema apresenta uma lista de comentários. (FE01)
4. O dono do blog escolhe a opção excluir comentário no comentário que deseja.
5. O sistema apresenta uma mensagem para confirma a ação de exclusão;
6. O dono do blog confirma a opção de excluir comentário.
7. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de exceção(FE01):**

No passo 3 do fluxo alternativo 1, caso não tem comentários no blog:

1. O sistema apresenta uma mensagem informando que não existem comentários no blog.
2. O caso de uso é encerrado.

**Pós-Condições:**

O comentário foi desassociado à publicação. 
