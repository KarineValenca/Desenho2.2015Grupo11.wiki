#Especificação de caso de uso - Avaliar publicação
##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
16/10|0.1|Murilo|Iniciação do documento; Especificação do caso de uso 12.

##Detalhamento de caso de uso caso de uso 10 - Avaliar Publicação
**Descrição:**

Esse caso de uso permite ao administrador do sistema analisar uma denúncia feita em algum blog, podendo confirmá-la ou excluí-la.

**Ator principal:**
Administrador do sistema.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o Administrador do sistema esteja devidamente autenticado.


**Fluxo Principal: (Avaliação Positiva da Publicação)**

1. O Leitor do blog acessa a página do blog que deseja avaliar as publicações.
2. O Leitor do blog escolhe a publicação que deseja avaliar.**(FA01)**
3. O Leitor do blog escolhe a opção "Gostei" na publicação.**(FA02)**
4. O caso de uso é encerrado.

**Fluxo Alternativo 1: (Avaliação Negativa da Publicação)**

No passo 2 do Fluxo Principal, o leitor do blog não quer avaliar positivamente a publicação:

1. O Leitor do blog escolhe a opção "Não Gostei" na publicação.**(FA03)**
2. O caso de uso é encerrado.

**Fluxo Alternativo 2: (Desfazer Gostei da Publicação)**

No passo 3 do Fluxo Principal, o leitor do blog deseja desfazer o gostei da publicação:

1. O Leitor do blog escolhe a opção "Desfazer Gostei" na publicação.
2. O caso de uso é encerrado.

**Fluxo Alternativo 3: (Desfazer Não Gostei da Publicação)**

No passo 1 do Fluxo Alternativo 1, o leitor do blog deseja desfazer o não gostei da publicação:

1. O Leitor do blog escolhe a opção "Desfazer Não Gostei" na publicação.
2. O caso de uso é encerrado.

**Pós condições:**

A quantidade de gostei da publicação é atualizada. A quantidade de não gostei da publicação é atualizada.
