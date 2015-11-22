#Especificação de caso de uso - Excluir publicação
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
22/09|0.1|Karine|Iniciação do documento; Especificação do caso de uso 06.

##Detalhamento de caso de uso caso de uso 07 - Alterar Publicação

**Descrição:**

Esse caso de uso permite ao utilizador e ao administrador do sistema excluir publicação de um blog. Caso seja uma publicação colaborativa, ela só poderá ser excluída se essa ainda não tiver sido aceita.

**Ator principal:**

Redator, Dono do Blog.

**Pré-condições:**
O dono do blog ou o redator está autenticado no sistema.


**Fluxo Principal:**

1. O dono do blog ou o redator acessa o painel do blog que deseja excluir uma publicação.
2. O dono do blog ou o redator escolhe a publicação que ele deseja excluir.
3. O dono do blog ou o redator escolhe excluir publicação.**[(RN10)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#210-regra-de-neg%C3%B3cio-10)**
4. O sistema apresenta solicita a confirmação da escolha.
5. O dono do blog ou o redator confirma a escolha.**(FE01)**
6. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de exceção 1(FE01):**

No passo 5 do fluxo principal, o dono do blog ou o redator deseja cancelar a escolha:

1. O dono do blog ou o redator escolhe cancelar a exclusão.
2. O caso de uso é encerrado

**Pós-condições**

A quantidade de publicações no blog foi decrementada. A lista de visualização de publicações do blog foi atualizada.
