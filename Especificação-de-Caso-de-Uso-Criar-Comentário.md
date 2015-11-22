##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
26/10|0.1|Murilo|Iniciação do documento; Especificação do caso de uso 17.


#1. Detalhamento de caso de uso 17 - Criar Comentário

**Descrição:**

Esse caso de uso permite ao utilizador criar comentários em publicações.
	
**Ator Principal:**

Utilizador do blog.

**Pré-condicões:**

Para realizar esse caso de uso, é necessário que o Utilizador esteja devidamente autenticado.

**Fluxo Principal:**

1. O utilizador acessa o blog que deseja.
2. O utilizador acessa a publicação que deseja.
3. O utilizador escolhe criar um novo comentário na publicação.
4. O sistema apresenta um formulário de preenchimento de dados de criação de comentário.**[(RN11)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#211-regra-de-neg%C3%B3cio-11)**
5. O utilizador preenche as informações do comentário.
6. O sistema valida as informações. **(FE01)** **[(RN11)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#211-regra-de-neg%C3%B3cio-11)**
7. O sistema apresenta mensagem confirmando a criação.
8. O caso de uso é encerrado.
				
**Fluxos de Exceção:**

**Fluxo de exceção 01(FE01):**

No passo 6 do Fluxo Principal, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 
2. O utilizador confirma que visualizou a mensagem
3. O caso de uso volta ao passo 2.

**Pós-condições:**

O sistema deve redirecionar para página do blog. 