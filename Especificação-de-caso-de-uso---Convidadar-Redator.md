#Especificação de caso de uso - Convidar Redator
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
22/10|0.1|João Henrique|Iniciação do documento; Especificação do caso de uso 13.


##Detalhamento de caso de uso caso de uso 13 - Convidar Redator
**Descrição:**

Esse caso de uso  permite ao dono do blog convidar o utilizador do sistema para ser um redator do seu blog.


**Ator principal:**

Dono do Blog.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o Dono do Blog esteja devidamente autenticado.


**Fluxo Principal: (Administrador confirmando denuncia de blog)**

1. O administrador do sistema escolhe visualizar denuncias.
2. O sistema redireciona para área de analise de denuncias.
3. O administrador do sistema seleciona denuncias de blogs. **(FA01) (FA02)**
4. O administrador confirma denuncia de algum blog. **(FA03)**
5. O sistema solicita confirmação do bloqueio do blog.
6. O administrador do sistema confirma a ação.
7. O sistema apresenta mensagem confirmando o bloqueio.
8. O caso de uso é encerrado.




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

O sistema deve redirecionar para página de painel administrativo do administrador do sistema. 