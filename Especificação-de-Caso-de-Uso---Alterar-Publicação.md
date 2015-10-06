#Especificação de caso de uso - Criar publicação
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
21/09|0.1|Murilo e Karine|Iniciação do documento; Especificação do caso de uso 07.

##Detalhamento de caso de uso caso de uso 07 - Alterar Publicação
**Descrição:**

Esse caso de uso permite ao utilizador alterar publicação de um blog. Caso seja uma publicação colaborativa, ela só poderá ser alterada se essa ainda não tiver sido aceita.

**Ator Principal:**

Utilizador.


**Pré-condições:**

Para realizar esse caso de uso, é necessário que o utilizador esteja devidamente autenticado no sistema.

**Fluxo Principal (Alteração pelo leitor):**

1. O leitor acessa o blog que deseja alterar publicação.
2. O leitor seleciona visualizar minha(s) publicação(ões).**(FE01)**
3. O leitor seleciona a publicação que deseja alterar.**[(RN07)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#27-regra-de-neg%C3%B3cio-07)**
4. O leitor preenche os dados que deseja alterar na publicação.**[(RN08)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#28-regra-de-neg%C3%B3cio-08)**
5. O leitor solicita o envio dos dados.
6. O sistema valida os dados preenchidos.**[(RN08)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#28-regra-de-neg%C3%B3cio-08) (FE02)**
7. O sistema apresenta mensagem confirmando a criação.
8. O caso de uso é encerrado.

				
**Fluxo Alternativo (Alteração pelo dono do blog ou redator):**

1. O dono do blog ou o redator acessa o painel do blog que deseja alterar uma publicação.
2. O dono do blog ou o redator escolhe alterar publicação.
3. O dono do blog ou o redator repreenche os dados da publicação que devem ser alterados.**[(RN08)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#28-regra-de-neg%C3%B3cio-08)**
4. O dono do blog ou o redator solicita o envio dos dados.
5. O sistema valida os dados preenchidos.**[(RN08)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#28-regra-de-neg%C3%B3cio-08) (FE02)**
6. O sistema apresenta mensagem confirmando a criação.
7. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de exceção 01(FE01):**

No passo 2 do Fluxo Principal, o leitor não tenha nenhuma publicação no blog:

1. O sistema apresenta uma mensagem informando a ocorrência. 
2. O usuário confirma que visualizou a mensagem.
3. O caso de uso volta ao passo 1.

**Fluxo de exceção 02(FE02):**

No passo 5 do Fluxo Alternativo ou no 6 passo do Fluxo Principal, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 
2. O usuário confirma que visualizou a mensagem.
3. O caso de uso volta ao passo 3 do Fluxo Alternativo ou passo 4 do Fluxo Principal.

**Pós-condições:**

O leitor é redirecionado para a página principal do blog em que a publicação esta ou será lançada.

