#Especificação de caso de uso - Realizar Login
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
08/09|0.1|Murilo|Iniciação do documento; Especificação do caso de uso 02.
28/09|0.2|Karine|Atualizado fluxo de exceção.

##1. Detalhamento do caso de uso 02 - Realizar Login

**Descrição:**

Esse caso de uso tem por objetivo validar e identificar o utilizador do sistema para que eventuais permissões lhe sejam concedidas no blog.
	
**Ator Principal:**

Utilizador do blog.

**Pré-condicões:**

Para realizar esse caso de uso, é necessário que o utilizador do sistema esteja devidamente registrado.
	
**Fluxo Principal:**

1. O utilizador do sistema escolhe indentificar-se.
2. O sistema apresenta ao utilizador um formulário de preenchimento de dados de identificação.**[(RN04)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#24-regra-de-neg%C3%B3cio-04)**
3. O utilizador preenche as informações.
4. O sistema valida as informações. **[(RN04)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#24-regra-de-neg%C3%B3cio-04)(FE01)**
5. O sistema apresenta mensagem de confirmação de identificação.
6. O caso de uso é encerrado.
				
**Fluxos de Excessão:**

**(FE01):** No passo 4 do Fluxo Principal, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem.

3. O caso de uso volta ao passo 2 do Fluxo Principal.

**Pós-condições:**

O sistema deve redirecionar para página de painel administrativo do utilizador. 