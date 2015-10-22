#Especificação de caso de uso - Convidar Redator
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
22/10|0.1|João Henrique|Iniciação do documento; Especificação do caso de uso 13.


##Detalhamento de caso de uso 13 - Convidar Redator
**Descrição:**

Esse caso de uso  permite ao dono do blog convidar o utilizador do sistema para ser um redator do seu blog.


**Ator principal:**

Dono do Blog.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o Dono do Blog esteja devidamente autenticado.


**Fluxo Principal: (Dono do Blog convidando um redator)**

1. O Dono do Blog acessa o painel administrativo.
2. O Dono do blog acessar o blog que quer adicionar um redator.
3. O Dono do Blog acessa Convidar redator.
4. O Dono do Blog informa o email que deseja convidar para ser o redador. **(FA01) (FA02)**
5. O sistema solicita a confirmação de do Dono do Blog.
6. O Dono do Blog confirma a ação.
7. O sistema valida o email informado.
8. O sistema apresenta mensagem que está esperando a confirmação do Redator Convidado
9. O caso de uso é encerrado.




**Fluxo Alternativo 1: (Administrador confirmando denuncia de publicação)**

No passo 3 do Fluxo Principal, o o administrador do sistema escolhe denuncias de publicação:

1. O administrador confirma denuncia de alguma publicação.
2. O sistema solicita confirmação do bloqueio da publicação.
3. O administrador do sistema confirma a ação.
4. O sistema apresenta mensagem confirmando o bloqueio.
5. O caso de uso é encerrado.


**Fluxo Alternativo 2: (Administrador cancelando denuncia de blog)**

No passo 3 do Fluxo Principal, o o administrador do sistema escolhe denuncias de publicação:

1. O administrador cancela denuncia de alguma publicação.
2. O sistema solicita confirmação da ação.
3. O administrador do sistema confirma a ação.
4. O sistema apresenta mensagem confirmando o cancelamento da denuncia.
5. O caso de uso é encerrado.

**Fluxo Alternativo 3: (Administrador cancelando denuncia de blog)**

No passo 4 do Fluxo Principal, o administrador do sistema escolhe cancelar uma denuncia de blog:

1. O administrador seleciona cancelar denuncia de algum blog.
2. O sistema solicita confirmação da ação.
3. O administrador do sistema confirma a ação.
4. O sistema apresenta mensagem confirmando o cancelamento da denuncia.
5. O caso de uso é encerrado.

**Pós condições:**

O sistema deve aguardar a confirmação de convite para redator do Blog. 