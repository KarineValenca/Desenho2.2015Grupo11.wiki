##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
24/09|0.1|Karine e Murilo|Iniciação do documento; Especificação do caso de uso 03.


#1. Detalhamento de caso de uso 3 - Criar Blog

**Descrição:**

Esse caso de uso tem por objetivo permitir ao dono do blog criar o blog para poder compartilhar conteúdos, além de classificar o tipo de conteúdo do blog.
	
**Ator Principal:**

Dono do blog.

**Pré-condicões:**

Para realizar esse caso de uso, é necessário que o Dono do blog esteja devidamente autenticado.

**Fluxo Principal:**

1. O dono do blog escolhe criar um novo blog.
2. O sistema apresenta um formulário de preenchimento de dados de criação de blog.**[(RN05)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#25-regra-de-neg%C3%B3cio-05)**
3. O dono do blog preenche as informações.
4. O sistema valida as informações. **(FE01)** **[(RN05)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#25-regra-de-neg%C3%B3cio-05)**
5. O sistema apresenta mensagem confirmando a criação.
6. O caso de uso é encerrado.
				
**Fluxos de Exceção:**

**Fluxo de exceção 01(FE01):**

No passo 4 do Fluxo Principal, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 
2. O utilizador confirma que visualizou a mensagem
3. O caso de uso volta ao passo 2.

**Pós-condições:**

O sistema deve redirecionar para página de painel administrativo do blog. 