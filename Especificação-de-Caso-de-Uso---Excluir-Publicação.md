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

Utilizador

**Pré-condições:**
 O utilizador está autenticado no sistema.

**Fluxo Principal(Exclusão pelo leitor):**

1. O leitor acessa o blog que deseja excluir uma publicação.
2. O leitor escolhe a opção de visualizar as suas sugestões de publicações.
3. O leitor escolhe a publicação que deseja excluir.**[(RN09)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#29-regra-de-neg%C3%B3cio-09)**
4. O sistema apresenta uma mensagem de confirmação.
5. O leitor confirma a escolha.**(FE01)**
6. O caso de uso é encerrado.

**Fluxo Alternativo 1(Exclusão pelo dono do blog ou redator):**

1. O dono do blog ou o redator acessa o painel do blog que deseja excluir uma publicação.
2. O dono do blog ou o redator escolhe a publicação que ele deseja excluir.
3. O dono do blog ou o redator escolhe excluir publicação.**[(RN10)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#210-regra-de-neg%C3%B3cio-10)**
4. O sistema apresenta solicita a confirmação da escolha.
5. O dono do blog ou o redator confirma a escolha.**(FE02)**
6. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de exceção 1(FE01):**

No passo 5 do fluxo principal, o leitor deseja cancelar a escolha:

1. O leitor escolhe cancelar a exclusão.
2. O caso de uso é encerrado.

**Fluxo de exceção 2(FE02):**

No passo 5 do fluxo alternativo 1, o dono do blog ou o redator deseja cancelar a escolha:

1. O dono do blog ou o redator escolhe cancelar a exclusão.
2. O caso de uso é encerrado

**Pós-condições**

A quantidade de publicações no blog foi decrementada. A lista de visualização de publicações do blog foi atualizada.
