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

1. O utilizador do sistema escolhe indentificar-se.
2. O sistema apresenta ao utilizador um formulário de preenchimento de dados de identificação.**[(RN04)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#24-regra-de-neg%C3%B3cio-04)**
3. O utilizador preenche as informações.
4. O sistema valida as informações. **[(RN04)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#24-regra-de-neg%C3%B3cio-04)(FE01)**
5. O sistema apresenta mensagem de confirmação de identificação.
6. O caso de uso é encerrado.

1. O dono do blog acessa o painel do blog que deseja excluir.
2. O dono do blog escolhe excluir o seu blog.
3. O sistema solicita a senha do perfil do dono do blog.
4. O dono do blog escreve sua senha.
5. O sistema autentica a senha.(FE01)
6. O sistema solicita confirmação da escolha.
7. O dono do blog confirma a escolha.(FE02)
8. O sistema apresenta mensagem confirmando a remoção.
9. O caso de uso é encerrado.

				
