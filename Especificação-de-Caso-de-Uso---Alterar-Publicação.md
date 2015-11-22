#Especificação de caso de uso - Alterar publicação
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
21/09|0.1|Murilo e Karine|Iniciação do documento; Especificação do caso de uso 07.

##Detalhamento de caso de uso caso de uso 07 - Alterar Publicação
**Descrição:**

Esse caso de uso permite ao utilizador alterar publicação de um blog. Caso seja uma publicação colaborativa, ela só poderá ser alterada se essa ainda não tiver sido aceita.

**Ator Principal:**

Dono do Blog, Redator.


**Pré-condições:**

Para realizar esse caso de uso, é necessário que o dono do blog ou o redator esteja devidamente autenticado no sistema.

				
**Fluxo Principal:**

1. O dono do blog ou o redator acessa o painel do blog que deseja alterar uma publicação.
2. O dono do blog ou o redator escolhe alterar publicação.
3. O dono do blog ou o redator repreenche os dados da publicação que devem ser alterados.**[(RN06)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#26-regra-de-neg%C3%B3cio-06)**
4. O dono do blog ou o redator solicita o envio dos dados.
5. O sistema valida os dados preenchidos.**[(RN06)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#26-regra-de-neg%C3%B3cio-06) (FE02)**
6. O sistema apresenta mensagem confirmando a criação.
7. O caso de uso é encerrado.

**Fluxos de Exceção:**


**Fluxo de exceção 01(FE01):**

No passo 5 do Fluxo Principal, caso algum dado recolhido seja inválido:

1. O sistema apresenta uma mensagem informando a ocorrência. 
2. O usuário confirma que visualizou a mensagem.
3. O caso de uso volta ao passo 3 do Fluxo Principal.

**Pós-condições:**

O conteúdo de uma publicação é atualizado.

