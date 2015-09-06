# Documento de Visão

###_ConTributeBlog_

###Histórico de Versão
**Data**|**Versão**|**Envolvidos**|**Descrição**
--------|----------|--------------|-------------
31/08|0.1|Karine, Leonardo, Murilo|Iniciação do documento; Inserção da descrição do problema, sentença de posição do produto e resumo dos usuários.
31/08|0.2|João, Karine|Adição da introdução e perspectiva do produto.
01/09|0.3|João, Karine, Murilo|Adição das necessidades, características e fishbone.
02/09|0.4|João, Karine, Leonardo, Murilo|Ajustes gerais e adição dos requisitos funcionais.
03/09|1.0|João, Karine, Murilo|Definição dos envolvidos adicionados e primeira versão finalizada.

##1. Introdução
Esse documento tem por objetivo apresentar o problema, as necessidades, as características, e os requisitos funcionais do contexto do **ConTributeBlog**, além de trazer a descrição dos envolvidos, dos usuários e do ambiente do usuário. Apresenta uma visão geral dos requisitos acordados com os _stakeholders_.

##2. Posicionamento
Essa seção explicita o problema a ser resolvido com o projeto. Contém a descrição do problema, o diagrama de causa-efeito (_fishbone_) e a sentença de posição do produto.

### 2.1 Descrição de problema
Para uma descrição mais clara e formal do problema, foi utilizado o _framework_ de descrição de problemas descrito na tabela 1.

**O problema:**|Dificuldade do compartilhamento de conteúdos de modo colaborativo e livre.
:---------------|:-------------------------------------------------------------------------
**Afeta:**|Usuários da Internet.
**Cujo impacto é:**|Informações centralizadas, dificuldade no acesso e na geração de conteúdos específicos.
**Uma solução bem sucedida seria:**|Um sistema que permite a qualquer pessoa publicar conteúdos.
Tabela 1 - Framework de descrição de problemas

### 2.2 Diagrama de causa-efeito
O diagrama de causa e efeito (fishbone) é um método para análise de Causas-Raíz. A técnica utiliza meios gráficos para relatar as causas dos problemas [1].
A figura 1 ilustra o diagrama causa-efeito desenvolvido para o projeto.
![](https://lh6.googleusercontent.com/s0hnik8sTUSJbx_R0bhzELDmryrTbTOccyebOdc4HLg0gfrQt65N3oUSN-Sw49Cn82JZQr7AdGvEt5Lr_FGcD7RQ4Cb6_zdg2yYq5wsYoWIsKxwAki1pa4QAEXkndVgTv1aKq5Q)
Figura 1 - Diagrama causa e efeito. Fonte: Autor.

### 2.3 Sentença de posição do produto
Essa seção contém um resumo do objetivo do produto e sua importância para os usuários. A tabela 2 apresenta a sentença de posição do produto.


Para|Usuários da Internet
:---|:------------------
Que|Desejam compartilhar informações e conteúdos
O (nome do produto)|_ConTributeBlog_
Que|Acesso a todas funcionalidades gratuitamente
Ao contrário de|_Blogger_
Nosso produto|Fornece código open-source e permite colaboração entre os usuários e donos de blogs do sistema _ConTributeBlog_, no aspecto de publicação de conteúdos.
Tabela 2 - Sentença de posição do produto.

##3. Descrição dos Envolvidos e dos Usuários
Essa seção contém uma descrição do perfil dos envolvidos e usuários do projeto, além de descrever as principais necessidades dos mesmos.

###3.1 Resumo dos Envolvidos
Nessa seção, estão descritos os envolvidos que se interessam pelo desenvolvimento do projeto, mas não são usuários finais [2]. A tabela 3 trás o resumo dos envolvidos com base nos papéis do Processo Unificado Ágil[4].

Nome|Descrição|Responsabilidades
----|---------|-----------------
Gerente de Configuração|Responsável por manter todo o ambiente de desenvolvimento para toda a equipe de desenvolvimento|João Henrique, Karine, Leonardo, Murilo
Desenvolvedor|Desenvolver e testar componentes de acordo com os padrões adotados para o projeto[3]|João Henrique, Karine, Leonardo, Murilo
Gerente de projeto|Gerencia a equipe, coordena a interação com o time, coordena a interação com os interesados.| João Henrique, Karine, Leonardo, Murilo
Revisor|Avalia o produto do projeto, e providência o feedback para o time.|Milene Serrano

Tabela 3 - Resumo dos envolvidos.	

### 3.2 Resumo dos usuários
São apresentados, nessa seção, resumos dos usuários finais do sistema. A tabela 4 contém o nome, a descrição e as responsabilidades de cada usuário:
			
Nome|Descrição|Responsabilidades
----|---------|-----------------
Dono do blog|Usuário que cria o blog e possui todos os privilégios disponíveis|Criar blog, criar publicação, moderar comentários, adicionar redatores.
Redator|Usuário que recebe direito de criar publicações no blog|Criar postagem, excluir postagem, editar postagem.
Leitor do blog|Usuário que acompanha as publicações do blog|Curtir publicação, comentar publicação, denunciar publicação, criar publicação colaborativa.
Administrador do sistema|Usuário que realiza a moderação de todo o sistema de blog|Moderar blogs, moderar contas.

Tabela 4 - Resumo dos usuários.

## 3.3 Principais Necessidades dos Usuário ou dos Envolvidos
Nessa seção, estão listadas as principais necessidades dos usuários, assim como uma solução proposta para essas necessidades. Na tabela 5 estão descritas as necessidades identificadas.

Indicador|Necessidade|Soluções propostas
---------|-----------|------------------
NEC01|Divulgar conteúdo|Permitir criar blogs, e conteúdo para o blog
NEC02|Contribuir na divulgação de conteúdo|Permitir que outros usuários, que não sejam redatores possam submeter conteúdos ao blog.
NEC03|Saber o que as pessoas pensam à respeito do conteúdo divulgado|Permitir ao proprietário do blog visualizar comentários feitos para o blog. 
NEC04|Saber a quantidade de pessoas  que acessam o conteúdo|Um sistema que quantifique os acessos na página
NEC05|Analisar os que as pessoas falam sobre os conteúdos|Um sistema que permita o proprietário do blog, controlar o que é dito nos comentários 
NEC06|Categorizar os conteúdos publicados|Um sistema que possibilite indicar a categoria de uma postagem no blog
NEC07|Gerenciar os utilizadores|Um sistema que possibilite o cadastro de novos utilizadores da plataforma, e poder ainda classificar como redatores
NEC08|Modificar o padrão de visualização dos conteúdos|Um sistema que possibilite a edição do documento de estilo referente ao blog.

Tabela 5 - Necessidades identificadas.
###4. Visão Geral do Produto

###5. Recursos do Produto

###6. Requisitos Funcionais

###7. Outros Requisitos do Produto

###8. Glossário

###9. Referências