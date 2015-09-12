#Modelo de Domínio

##Histórico de Versão
Data|Versão|Envolvidos|Descrição
----|------|----------|---------
09/09|0.1|Karine, João|Criação da estrutura inicial do documento, e finalizada primeira versão do documento.
12/09|0.2|Karine|Atualização do diagrama

##1. Introdução
Esse documento tem por objetivo apresentar o modelo de domínio. A finalidade desse modelo é apresentar os produtos e eventos importantes para o domínio do negócio, detalhar uma entidade de negócio e comparar formalmente os resultados da modelagem de objeto com a visão dos envolvidos. [1]

##2. Unidades organizacionais
Nessa seção, as unidades organizacionais(domínios) serão apresentadas e as relações entre elas serão descritas.[2]

###2.1 Utilizador
Esse domínio diz respeito à todos os usuários do sistema. Assim, está englobado o dono do blog, o redator e o leitor. Se relaciona com comentários, o utilizador pode fazer muitos comentários; com publicação, ele pode publicar muitas publicações; com blog, ele pode possuir vários blogs; e com denúncias, ele fazer várias denúncias

###2.2 Blog
Esse domínio diz respeito aos blog criados pelo utilizador. Se relaciona com utilizador, ele pode ter vários utilizadores; com publicação, ele pode ter várias publicações; e com denúncias, ele pode ter várias denúncias.

###2.3 Publicação
Esse domínio diz respeito às publicações que estão em um blog e são feitas por um utilizador. Se relaciona com o utilizador, uma publicação pertence a um utilizador; com blog, uma publicação pertence a um blog; com comentário, uma publicação pode ter vários comentários; e com denúncia, uma publicação pode ter várias denúncias.

###2.4 Comentário
Esse domínio diz respeito aos comentários de uma publicação que são feitos por utilizadores. Se relaciona com utilizador, um comentário pertence a um utilizador; e com  publicação, um comentário pertence a uma publicação.

###2.5 Denúncia
Esse domínio diz respeito às denúncias feitas pelo utilizador a um blog ou a uma publicação. Se relaciona com utilizador, uma denúncia é feita por um utilizador; com publicação, uma denúncia pertence a uma publicação; e com blog, uma denúncia pertence a um blog.
	
##3. Diagrama de domínio
![](https://lh5.googleusercontent.com/cqtZU_ax7xMvTIl_VRyVvb4wbV9una1TBJ6TJ0zPeEx7GSR6bx3ElkxeKBOB9tf6H_gI5uQbvfngwrVeJTk-zXWZ_fn-o65-mQI40LHt4toLnEx4nYFhEQcS8fuyOciYRunOmNo2)
Imagem 1. Diagrama de Domínio. Fonte: Autor

##4. Referências
[1] **Detalhamento do Fluxo de Trabalho: Desenvolver um Modelo de Domínio**. Disponível em: <http://www.wthreex.com/rup/process/workflow/busmodel/wfs_dm.htm>. Acesso em 09 setembro 2015.

[2] **Relatório: Relatório Sintético do Modelo de Objeto de Negócios**. Disponível em: <http://www.wthreex.com/rup/process/reports/re_bom.htm>. Acesso em 09 setembro 2015.

