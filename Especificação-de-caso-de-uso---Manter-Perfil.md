##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
07/09|0.1|João, Murilo, Karine|Iniciação do documento; Especificação do caso de uso 01.
25/09|0.2|Karine|Alteração do _template_ do caso de uso.

##Especificação de caso de uso - Manter Perfil

**Escopo:** Aplicação ConTributeBlog

**Nível:** Objetivo do Usuário

**Ator Principal**: Utilizador do blog.

**Interessados e interesses:**

**Pré-condições:** Não existem pré condições.

**Garantias de sucesso(ou Pós-Condições):** O sistema deve enviar um _e-mail_ de boas vindas ao _e-mail_ cadastrado com sucesso.

**Cenário de sucesso Principal:**

_**1. Criar perfil**_

1. O utilizador do sistema escolhe Criar um registro.

2. O sistema apresenta ao utilizador um formulário de preenchimento de dados pessoais e termos de uso e publicação de conteúdo.**[(RN01)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#21-regra-de-neg%C3%B3cio-01)[(RN02)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#22-regra-de-neg%C3%B3cio-02)**

3. O utilizador preenche as informações.

4. O sistema solicita confirmação do propósito do utilizador.

5. O sistema valida as informações.**[(RN01)](https://github.com/KarineValenca/Desenho2.2015Grupo11
/wiki/Regras-de-Neg%C3%B3cio#21-regra-de-neg%C3%B3cio-01)[(RN02)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#22-regra-de-neg%C3%B3cio-02)**

6. O sistema apresenta mensagem de confirmação de registro.

7. O caso de uso é encerrado.

**Fluxos Alternativos**

_**2. Alterar perfil**_

1. O utilizador do sistema se identifica no sistema.

2. O sistema válida dados de identificação.

3. O utilizador do sistema acessa seu perfil.

4. O utilizador do sistema escolhe Alterar perfil.

5. O sistema apresenta ao utilizador um formulário de alteração de dados.**[(RN03)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#-23-regra-de-neg%C3%B3cio-03)**

6. O usuário preenche os dados que deseja alterar.

7. O sistema valida as informações.**[(RN03)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Regras-de-Neg%C3%B3cio#-23-regra-de-neg%C3%B3cio-03)**

8. O sistema apresenta mensagem de confirmação.

9. O caso de uso é encerrado.

_**3. Excluir Perfil**_

1. O utilizador do sistema se identifica no sistema.

2. O sistema válida dados de identificação.

3. O utilizador do sistema acessa seu perfil

4. O utilizador do sistema escolhe Excluir perfil.

5. O sistema solicita ao utilizador fornecimento de sua senha.

6. O utilizador preenche sua senha.

7. O sistema valida a senha.

8. O sistema apresenta uma mensagem de confirmação.

9. O caso de uso é encerrado.

**Fluxos de Exceção:**

_**1.4.a. O utilizador decide mudar de idéia em relação ao seu cadastro:**_

1. O utilizador escolhe cancelar seu cadastro.

2. O caso de uso volta no passo 1.

_**1.5.a. Alguma informação inserida pelo utilizador é inválida:**_

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem.

3. O caso de uso é retomado no passo 2.

_**2.2.a. / 3.2.a. Alguma informação de identificação do utilizador é inválida:**_

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem.

3. O caso de uso é retomado no passo 1. 

_**2.7a. / 3.7.a. Alguma informação recolhida é inválida:**_

1. O sistema apresenta uma mensagem informando a ocorrência. 

2. O utilizador confirma que visualizou a mensagem

3. O caso de uso é retomado no passo 5.

**Frequência de Ocorrência:** Poderia ser quase contínuo.
