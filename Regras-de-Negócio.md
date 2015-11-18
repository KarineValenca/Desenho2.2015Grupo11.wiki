#Regras de negócio

##_ConTributeBlog_

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|--------
07/09|0.1|João, Karine, Murilo|Criada estrutura inicial do documento, inseridos itens 1 e 2
10/09|0.2|Karine, Murilo|Inserida regra de negócio 4
28/09|0.3|Karine, Murilo|Inserida regra de negócio 5
02/09|0.4|Karine, Murilo|Inserida regra de negócio 6, 7, 8
31/10|0.5|Karine|Atualizada regra de negócio 14.

##1. Introdução
Esse documento tem por objetivo	definir as regras de negócio cabíveis ao negócio.

##2. Definições
Nessa seção, estão descritas as regras de negócio. Caso necessário, as regras de negócio serão reunidas em grupos, para melhor entendimento[1].

###<a name="rn01"></a>2.1 Regra de negócio 01
Essa regra de negócio define as informações necessárias para que usuário seja cadastrado no sistema e a validação dessas informações.

A tabela a seguir apresenta os campos e as validações necessárias.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID|-|Automático e não editável|Sim|Sim
Nome|-|-|Sim|Não
Sobrenome|-|-|Sim|Não
Data Nascimento|DD/MM/YYYY|-|Sim|Não
Email|-|-|Sim|Sim
Gênero|-|Masculino, Feminino|Sim|Não
Senha|-|-|Sim|Não
Apelido|-|-|Sim|Sim

Tabela 1. Regra de negócio 01

###<a name="rn02"></a>2.2 Regra de negócio 02
Essa regra de negócio é uma declaração de direitos, responsabilidades e termos de uso do Contribute Blog, ela está descrita no [Documento de Declaração de Direitos Responsabilidades e Termos de Uso]
(https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Documento-de-Declara%C3%A7%C3%A3o-de-Direitos-Responsabilidades-e-Termos-de-Uso).

###<a name="rn03"></a> 2.3 Regra de negócio 03
Essa regra de negócio define quais dados o usuário pode alterar em seu perfil.

Campo|Formato|Valores|Obrigatoriedade
-----|-------|-------|---------------
Nome|-|-|Sim
Sobrenome|-|-|Sim
Data Nascimento|DD/MM/YYYY|-|Sim
Gênero|-|Masculino, Feminino|Sim
Senha|-|-|Sim

Tabela 2. Regra de negócio 03

###<a name="rn04"></a>2.4 Regra de negócio 04

Preenchimento do formulário de identificação e validação de informações.

A tabela a seguir apresenta os campos a serem preenchidos e as validações necessárias.

Campo|Formato|Valores|Obrigatoriedade
-----|-------|-------|---------------
Email|-|-|Sim
Senha|-|-|Sim

Tabela 3. Regra de negócio 04

###<a name="rn05">2.5 Regra de negócio 05

Preenchimento de formulário de identificação de informações do blog.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID|-|Automático e não editável|Sim|Sim
Título|-|-|Sim|Não
Data Criação|DD/MM/YYYY|Automático e não editável|Sim|Não
Categoria|-|-|Sim|Não

Tabela 4. Regra de negócio 05

###<a name="rn06">2.6 Regra de negócio 06
Preenchimento de formulário de informações da publicação.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
ID|-|Automático e não editável|Sim|Sim
Título da Publicação|-|-|Sim|Não
Data Criação|DD/MM/YYYY|Automático|Sim|Não
Categoria|-|-|Sim|Não
Conteúdo da Publicação|-|-|Sim|Não

Tabela 5. Regra de negócio 06

###<a name="rn07">2.7 Regra de negócio 07
O sistema deve mostrar para o leitor do sistema a opção de "Alterar Publicação" apenas em publicações que não foram aceitas.

###<a name="rn08">2.8 Regra de negócio 08

Preenchimento de formulário de identificação de informações da publicação.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
Título da Publicação|-|-|Sim|Não
Categoria|-|-|Sim|Não|
Conteúdo da Publicação|-|-|Sim|Não

Tabela 6. Regra de negócio 08

###<a name="rn09">2.9 Regra de negócio 09 

O leitor só pode excluir publicações que ainda não foram aceitas pelo dono do blog.


###<a name="rn10">2.10 Regra de negócio 10

Caso o utilizador seja um dono do blog, ele pode excluir qualquer publicação feita no blog, se for redator, ele só pode excluir publicações próprias.

###<a name="rn11">2.11 Regra de negócio 11

Preenchimento de formulário de dados da denúncia.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
idDenuncia|Int|Automático|Sim|Sim
data|Date|Automático|Sim|Não|
conteudo|String|-|Sim|Não
idUtilizador|Int|Automático|Sim|Não

Tabela 7. Regra de negócio 11

###<a name="rn12">2.12 Regra de negócio 12

Restrição de campos que devem ser exibidos ao listar blogs.

A tabela a seguir apresenta os campos a serem exibidos.

Campo|Formato|
-----|-------|
Titulo|String|
Categoria|String|
Tabela 8. Regra de negócio 12

###<a name="rn13">2.13 Regra de negócio 13

Preenchimento de formulário de criar comentário.

A tabela a seguir apresenta os campos a serem preenchidos.

Campo|Formato|Valores|Obrigatoriedade|Unicidade
-----|-------|-------|---------------|---------
idComentario|Int|Automático|Sim|Sim
descricao|String|-|Sim|Não
conteudo|String|-|Sim|Não
data|Date|yyyy-MM-dd|Sim|Não
idPublicacao|Int|Automático|Sim|Não
idUtilizador|Int|Automático|Sim|Não

Tabela 9. Regra de negócio 13

###<a name="rn14">2.14 Regra de negócio 14

Formulário de comentário que deve ser exibido.

A tabela a seguir apresenta os campos a serem exibidos.

Campo|Formato|
-----|-------|
data do comentario|Date|
conteudo|String|
nome do utilizador|String|

Tabela 10. Regra de negócio 14

###<a name="rn15">2.15 Regra de negócio 15

A apresentação do convite de redator deve conter:
* Nome do Blog
* Link do Blog
* Aceitar
* Recusar 

##3. Referências
[1]**Artefato: Regras de Negócio**. Disponível em: <http://www.wthreex.com/rup/process/artifact/ar_brules.htm>. Acesso em 07 setembro 2015.


##3. Referências
[1]**Artefato: Regras de Negócio**. Disponível em: <http://www.wthreex.com/rup/process/artifact/ar_brules.htm>. Acesso em 07 setembro 2015.


