#Especificação de caso de uso - Aceitar convite de redator
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
17/11|0.1|Karine|Iniciação do documento; Especificação do caso de uso 14.

##Detalhamento de caso de uso caso de uso 14 - Aceitar convite de redator
**Descrição:**

Esse caso de uso permite que o utilizador do sistema aceite um convite para se tornar um redator do blog.

**Ator Principal:**

Redator.

**Pre-condições:**

Para realizar esse caso de uso é necessário que o redator esteja autenticado no sistema.

**Fluxo Principal:(Aceite do convite)**

1. O redator acessa seu painel administrativo de usuário.
2. O redator acessa a opção de ver convites de redator.
3. O sistema apresenta a lista de convites. **(FE01) [(RN15)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#215-regra-de-neg%C3%B3cio-15)**
4. O redator escolhe aceitar o convite de redator.**(FA01)**
5. O sistema apresenta uma mensagem de confirmação.
6. O caso de uso é encerrado.

**Fluxo Alternativo 1:(FA01)(Recusa do convite)**

No passo 4 do fluxo principal, caso o redator não queria aceitar o convite, o seguinte fluxo é executado:

1. O redator escolhe recusar o convite de redator.
2. O sistema apresenta uma solicitação de confirmação da ação.
3. O redator confirma a ação.
4. O caso de uso é encerrado.

**Fluxo de Exceção:**

**Fluxo de exceção 01:(FE01)**

No passo 3 do fluxo principal, caso não exista convites a serem exibidos, o seguinte fluxo é executado:

1. O sistema apresenta uma mensagem informando que não há convites.
2. O caso de uso é encerrado.

**Pós-condições**

O redator é adicionado ao blog.

