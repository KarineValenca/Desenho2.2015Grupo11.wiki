##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
07/09|0.1|João, Murilo, Karine|Iniciação do documento; Especificação do caso de uso 01.
25/09|0.2|Karine|Atualização dos fluxos de exceção.

#1. Detalhamento de caso de uso 1 - Manter Perfil
**Descrição:**

Esse caso de uso permite ao usuário a registrar inicialmente suas informações para poder utilizar os recursos do blog.
    
**Ator Principal:**

Utilizador do blog.

**Pré-condicões:**

Para realizar esse caso de uso não existem pré-condições que devam ser atendidas.


**Fluxo principal (Criar perfil):**

1. O utilizador do sistema escolhe Criar um registro.

2. O sistema apresenta ao utilizador um formulário de preenchimento de dados pessoais e termos de uso e publicação de conteúdo.**[(RN01)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#21-regra-de-neg%C3%B3cio-01)[(RN02)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#22-regra-de-neg%C3%B3cio-02)**

3. O utilizador preenche as informações.

4. O sistema solicita confirmação do propósito do utilizador.**(FE01)**

5. O sistema valida as informações.**[(RN01)](https://github.com/KarineValenca/Desenho2.2015Grupo11
/wiki/Regras-de-Neg%C3%B3cio#21-regra-de-neg%C3%B3cio-01) [(RN02)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#22-regra-de-neg%C3%B3cio-02) (FE02)**

6. O sistema apresenta mensagem de confirmação de registro.

7. O caso de uso é encerrado.

**Fluxo Alternativo 1 (Alterar perfil):**

1. O utilizador do sistema se identifica no sistema.

2. O sistema válida dados de identificação. **(FE03)**

3. O utilizador do sistema acessa seu perfil.

4. O utilizador do sistema escolhe Alterar perfil.

5. O sistema apresenta ao utilizador um formulário de alteração de dados.**[(RN03)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#-23-regra-de-neg%C3%B3cio-03)**

6. O usuário preenche os dados que deseja alterar.

7. O sistema valida as informações.**[(RN03)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#-23-regra-de-neg%C3%B3cio-03) (FE04)**

8. O sistema apresenta mensagem de confirmação.

9. O caso de uso é encerrado.

**Fluxo Alternativo 2 (Excluir perfil):**

1. O utilizador do sistema se identifica no sistema.

2. O sistema válida dados de identificação. **(FE03)**

3. O utilizador do sistema acessa seu perfil

4. O utilizador do sistema escolhe Excluir perfil.

5. O sistema solicita ao utilizador fornecimento de sua senha.

6. O utilizador preenche sua senha.

7. O sistema valida a senha. **(FE04)**

8. O sistema apresenta uma mensagem de confirmação.

9. O caso de uso é encerrado.

**Fluxos de Exceção:**

**Fluxo de Exceção 01 (FE01):**

No passo 4 do fluxo principal, o utilizador decide mudar de ideia em relação ao seu cadastro:

1. O utilizador escolhe cancelar seu cadastro.

2. O caso de uso é encerrado.

**Fluxo de Exceção 02 (FE02):**

No passo 5 do fluxo principal, alguma informação inserida pelo utilizador é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem.

3. O caso de uso é retomado no passo 2 do fluxo principal.

**Fluxo de Exceção 03 (FE03):**

No passo 2 do fluxo anternativo 1 e no passo 2 do fluxo alternativo 2, alguma informação de identificação do utilizador é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem.

3. O caso de uso é retomado no passo 1 dessses fluxos. 

**Fluxo de exceção 4 (FE04):**

No passo 7 do fluxo alternativo 1 e no passo 7 do fluxo alternativo 2, alguma informação recolhida é inválida:

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem

3. O caso de uso é retomado no passo 5 desses fluxos.

**Pós-condições:**

O sistema deve enviar um *e-mail* de boas vindas ao *e-mail* cadastrado com sucesso. 
