#Especificação de caso de uso - Excluir Blog
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
21/09|0.1|Murilo e Karine|Iniciação do documento; Especificação do caso de uso 04.

##1. Detalhamento do caso de uso 04 - Excluir Blog

**Descrição:**

Esse caso de uso permite ao dono do blog e ao administrador do sistema excluir blog.

**Ator Principal:**

Dono do blog.

**Pré-condicões:**

Para realizar esse caso de uso, é necessário que o Dono do blog e o administrador do sistema estejam devidamente autenticados.
	
**Fluxo Principal:**

1. O dono do blog acessa o painel do blog que deseja excluir.
2. O dono do blog escolhe excluir o seu blog.
3. O sistema solicita a senha do perfil do dono do blog.
4. O dono do blog escreve sua senha.
5. O sistema autentica a senha.**(FE01)**
6. O sistema solicita confirmação da escolha.
7. O dono do blog confirma a escolha.**(FE02)**
8. O sistema apresenta mensagem confirmando a remoção.
9. O caso de uso é encerrado.

**Fluxo Alternativo (Exclusão pelo administrador do sistema):**

O administrador do sistema escolhe excluir um blog.
O sistema solicita identificação do blog.
O sistema solicita a senha do administrador do sistema.
O administrador do sistema escreve sua senha.
O sistema autentica a senha.**(FE03)**
O sistema solicita confirmação da escolha.
O Administrador confirma a escolha. **(FE04)**
O sistema apresenta mensagem confirmando remoção.
O caso de uso é encerrado.

**Fluxos de Excessão:**

**(FE01):**No passo 5 do Fluxo Principal, alguma informação recolhida é inválida, o sistema apresenta uma mensagem informando a ocorrência. O caso de uso volta no passo 3.

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem.
3. O caso de uso é retomado no passo 3 do Fluxo Principal.

**(FE02):**No passo 7 do Fluxo Principal, o dono do blog cancela a escolha, o sistema apresenta uma mensagem informando sucesso. O caso de uso volta no passo 1.

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem.
3. O caso de uso é retomado no passo 1 do Fluxo Principal.

**(FE03):**No passo 5 do Fluxo Alternativo, alguma informação recolhida é inválida, o sistema apresenta uma mensagem informando a ocorrência. O caso de uso volta no passo 4.

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem.
3. O caso de uso é retomado no passo 4 do Fluxo Principal.

**(FE04):**No passo 7 do Fluxo Alternativo, o administrador do sistema cancela a escolha, o sistema apresenta uma mensagem informando sucesso. O caso de uso volta no passo 2.

1. O sistema apresenta uma mensagem informando a ocorrência.
2. O utilizador confirma que visualizou a mensagem.
3. O caso de uso é retomado no passo 2 do Fluxo Principal.

**Pós-condições:**
 
O sistema deve redirecionar para página de painel administrativo especifica de cada tipo de perfil. 


				
