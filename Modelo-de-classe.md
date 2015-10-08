#Documento de modelo de classe

###_ConTributeBlog_


###Histórico de Versões
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
11/09|0.1|Murilo|Iniciação do documento;
12/09|0.2|Murilo|Finalização construção.
27/09|0.3|João, Karine, Murilo|Atualização do modelo de classe.
08/10|0.4|João, Karine, Murilo|Atualização do modelo de classe.


##1. Introdução
Esse documento tem por objetivo apresentar todas as classes de domínio da aplicação bem como suas associações, agregações e hierarquia. Sobretudo é parte do objetivo trazer um diagrama de classes, mostrando a participação de trabalhadores de negócios e entidades de negócios. [1]

##2. Hierarquia de Modelo de Design
###2.1 Utilizador
É uma classe de modelo generalizada (mãe).

Esta classe possui ligação primária com as seguintes classes: Denuncia; Comentário.

Possui algumas atribuições comuns como: realizar comentários em postagens; submeter uma postagem a um blog; realizar denuncias de comentários, postagens e propriamente de blogs.

**Relacionamentos:**
* Um Utilizador pode ou não fazer Comentários.
* Um Utilizador pode ou não realizar Denuncias.

###2.2 Dono do blog
É uma classe modelo especificação da classe Utilizador (filha).

Esta classe possui ligação primária com a seguinte classe: Blog;

Possui algumas atribuições específicas como: criar blog; apagar blog; criar postagem; convidar redator para seu blog.

**Relacionamentos:**
* Um Dono do blog necessariamente deve possuir um Blog.

###2.3 Redator
É uma classe modelo especificação da classe Utilizador (filha).

Esta classe possui ligação primária com as seguintes classes: Blog;

Possui algumas atribuições específicas como: criar postagem no blog que foi convidado; alterar postagem no blog que foi convidado.

**Relacionamentos:**
* Um Redator necessariamente deve possuir um Blog.

###2.4 Blog
É uma classe modelo.

Esta classe possui ligação primária com as seguintes classes: Postagem; Redator; Dono do blog.

Possui algumas atribuições específicas como: mudar design de layout; listar postagens relacionadas a ela; listar suas postagens mais vistas; listar por categoria;

**Relacionamentos:**
* Um Blog pode ou não conter Postagem.
* Um Blog pode ou não possuir Redator.
* Um Blog necessariamente deve posuir um Dono do blog.

###2.5 Postagem
É uma classe modelo.

Esta classe possui ligação primária com as seguintes classes: Blog; Comentário; Conteúdo.

**Relacionamentos:**
* Postagem necessariamente deve possuir um Conteúdo.
* Uma Postagem necessariamente contem um Blog.
* Uma Postagem pode ou não conter um Comentário.
		
###2.6 Comentário
É uma classe modelo.

Esta classe possui ligação primária com a seguinte classe: Conteúdo; Postagem; Utilizador.

**Relacionamentos:**
* Um Utilizador pode ou não fazer Comentários.
* Uma Postagem pode ou não conter Comentários.
* Um Conteúdo necessariamente possui um Comentário.

###2.7 Conteúdo
É uma classe modelo.

Esta classe possui ligação primária com a seguinte classe: Denuncia; Postagem; Comentário.

**Relacionamentos:**
* Uma Denuncia necessariamente deve possuir um Conteúdo.
* Um Comentário necessariamente deve possuir um Conteúdo.	
* Uma Postagem necessariamente deve possuir um Conteúdo.

###2.8 Denúncia
É uma classe modelo.

Esta classe possui ligação primária com a seguinte classe: Utilizador; Conteúdo.

**Relacionamentos:**
* Um Conteúdo pode ou não possuir uma Denuncia.
* Um Utilizador pode ou não realizar uma Denuncia.	

##3. Diagramas de classe
![](http://3.bp.blogspot.com/-bpdF206L_08/Vhbp5CGS_cI/AAAAAAAAAG0/KTygeDhqLu0/s1600/Diagrama%2Bde%2BClasse%2BDesenho%2B-%2BConTribute%2B0.6.png)

##4. Referências
[1]**Diretrizes:  Diagrama de Classes no Modelo de Objetos de Negócios**. Disponível em <http://www.wthreex.com/rup/process/modguide/md_bclsd.htm>. Acesso em 12 setembro 2015.
