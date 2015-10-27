# Documento de Visão

### _ConTributeBlog_

###Histórico de Versão
**Data**|**Versão**|**Envolvidos**|**Descrição**
--------|----------|--------------|-------------
31/08|0.1|Karine, Leonardo, Murilo|Iniciação do documento; Inserção da descrição do problema, sentença de posição do produto e resumo dos usuários.
31/08|0.2|João, Karine|Adição da introdução e perspectiva do produto.
01/09|0.3|João, Karine, Murilo|Adição das necessidades, características e fishbone.
02/09|0.4|João, Karine, Leonardo, Murilo|Ajustes gerais e adição dos requisitos funcionais.
03/09|1.0|João, Karine, Murilo|Definição dos envolvidos adicionados e primeira versão finalizada.
07/09|1.1|João, Karine, Murilo|Refinamento das necessidades, características e requisitos funcionais.
07/10|1.2|Karine|Retirado requisito 12.

##1. Introdução
Esse documento tem por objetivo apresentar o problema, as necessidades, as características, e os [requisitos](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#requisito) funcionais do contexto do **ConTributeBlog**, além de trazer a descrição dos envolvidos, dos usuários e do ambiente do usuário. Apresenta uma visão geral dos requisitos acordados com os [_stakeholders_](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#stakeholder).

##2. Posicionamento
Essa seção explicita o problema a ser resolvido com o projeto. Contém a descrição do problema, o diagrama de causa-efeito [(_fishbone_)](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#fishbone) e a sentença de posição do produto.

### 2.1 Descrição de problema
Para uma descrição mais clara e formal do problema, foi utilizado o [_framework_](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#framework) de descrição de problemas descrito na tabela 1.

<table>
  <tr>
    <td>O problema:</td>
    <td>Dificuldade do compartilhamento de conteúdos de modo colaborativo e livre.</td>
  </tr>
  <tr>
    <td>Afeta:</td>
    <td>Usuários da Internet.</td>
  </tr>
  <tr>
    <td>Cujo impacto é:</td>
    <td>Informações centralizadas, dificuldade no acesso e na geração de conteúdos específicos.</td>
  </tr>
  <tr>
    <td>Uma solução bem sucedida seria:</td>
    <td>Um sistema que permite a qualquer pessoa publicar conteúdos.</td>
  </tr>
</table>
Tabela 1 - Framework de descrição de problemas

### 2.2 Diagrama de causa-efeito
O diagrama de causa e efeito (fishbone) é um método para análise de Causas-Raíz. A técnica utiliza meios gráficos para relatar as causas dos problemas [1].
A figura 1 ilustra o diagrama causa-efeito desenvolvido para o projeto.
![](https://lh6.googleusercontent.com/s0hnik8sTUSJbx_R0bhzELDmryrTbTOccyebOdc4HLg0gfrQt65N3oUSN-Sw49Cn82JZQr7AdGvEt5Lr_FGcD7RQ4Cb6_zdg2yYq5wsYoWIsKxwAki1pa4QAEXkndVgTv1aKq5Q)
Figura 1 - Diagrama causa e efeito. Fonte: Autor.

### 2.3 Sentença de posição do produto
Essa seção contém um resumo do objetivo do produto e sua importância para os usuários. A tabela 2 apresenta a sentença de posição do produto.
<table>
  <tr>
    <td>Para</td>
    <td>Usuários da Internet</td>
  </tr>
  <tr>
    <td>Que</td>
    <td>Desejam compartilhar informações e conteúdos</td>
  </tr>
  <tr>
    <td>O (nome do produto)</td>
    <td>ConTributeBlog</td>
  </tr>
  <tr>
    <td>Que</td>
    <td>Permite acesso a todas funcionalidades gratuitamente</td>
  </tr>
  <tr>
    <td>Ao contrário de</td>
    <td><a href="https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#blogger">Blogger</a></td>
  </tr>
  <tr>
    <td>Nosso produto</td>
    <td>Fornece código <a href="https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#open-source">open-source</a> e permite colaboração entre os usuários e donos de <a href="https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#blog">blogs</a> do sistema ConTributeBlog, no aspecto de publicação de conteúdos.</td>
  </tr>
</table>
Tabela 2 - Sentença de posição do produto.

##3. Descrição dos Envolvidos e dos Usuários
Essa seção contém uma descrição do perfil dos envolvidos e usuários do projeto, além de descrever as principais necessidades dos mesmos.

###3.1 Resumo dos Envolvidos
Nessa seção, estão descritos os envolvidos que se interessam pelo desenvolvimento do projeto, mas não são usuários finais [2]. A tabela 3 trás o resumo dos envolvidos com base nos papéis do [Processo Unificado Ágil](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#processo-unificado-%C3%81gil)[4].

Nome|Descrição|Responsabilidades
----|---------|-----------------
Gerente de Configuração|Responsável por manter todo o ambiente de desenvolvimento para toda a equipe de desenvolvimento|João Henrique, Karine, Murilo
Desenvolvedor|Desenvolver e testar componentes de acordo com os padrões adotados para o projeto[3]|João Henrique, Karine, Murilo
Gerente de projeto|Gerencia a equipe, coordena a interação com o time, coordena a interação com os interesados.| João Henrique, Karine, Murilo
Revisor|Avalia o produto do projeto, e providência o feedback para o time.|Milene Serrano

Tabela 3 - Resumo dos envolvidos.	

###<a name="usuarios"></a>3.2 Resumo dos usuários
São apresentados, nessa seção, resumos dos usuários finais do sistema. A tabela 4 contém o nome, a descrição e as responsabilidades de cada usuário:
			
Nome|Descrição|Responsabilidades
----|---------|-----------------
Dono do blog|Usuário que cria o blog e possui todos os privilégios disponíveis|Criar blog, criar publicação, moderar comentários, adicionar redatores.
Redator|Usuário que recebe direito de criar publicações no blog|Criar postagem, excluir postagem, editar postagem.
Leitor do blog|Usuário que acompanha as publicações do blog|Curtir publicação, comentar publicação, denunciar publicação, criar publicação colaborativa.
Administrador do sistema|Usuário que realiza a moderação de todo o sistema de blog|Moderar blogs, moderar contas.

Tabela 4 - Resumo dos usuários.

### 3.3 Principais Necessidades dos Usuário ou dos Envolvidos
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
NEC09|Controlar blogs e utilizadores do sistema|Um sistema que permite a um administrador gerenciar blogs e utilizadores.


Tabela 5 - Necessidades identificadas.

##4. Visão Geral do Produto
Nessa seção, encontra-se uma visão de nível superior do produto [2]. Contém a perspectiva do produto.
###4.1 Perspectiva do produto
Este produto tem como objetivo ser uma solução open-source, para a publicação de conteúdos em formato de blog. Com essa ideia, pretendemos contar com apoio dos leitores do blog para contribuição de conteúdos.

##5. Recursos do Produto
Todos os recursos do produto que propiciam benefícios aos usuários, estão descritos nessa seção. A tabela 6 contém as características do sistema identificadas a partir de cada necessidade dos usuários.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Indicador Necessidades</th>
    <th class="tg-031e">Indicador Características</th>
    <th class="tg-031e">Descrição</th>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">NEC01</td>
    <td class="tg-031e">CAR01</td>
    <td class="tg-031e">Permitir a criação de um blog</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR02</td>
    <td class="tg-031e">Permitir a criação de uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">NEC02</td>
    <td class="tg-031e">CAR03<br></td>
    <td class="tg-031e">Submeter uma publicação de conteúdo em um blog<br></td>
  </tr>
  <tr>
    <td class="tg-031e">CAR04</td>
    <td class="tg-031e">Analisar proposta de publicação de conteúdo</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">NEC03</td>
    <td class="tg-031e">CAR05</td>
    <td class="tg-031e">Permitir a avaliação das publicações</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR06</td>
    <td class="tg-031e">Permitir a criação de comentários em publicações</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR07</td>
    <td class="tg-031e">Permitir a denúncia de conteúdo</td>
  </tr>
  <tr>
    <td class="tg-031e">NEC04</td>
    <td class="tg-031e">CAR08</td>
    <td class="tg-031e">Gerar relatórios referentes ao blog</td>
  </tr>
  <tr>
    <td class="tg-031e">NEC05</td>
    <td class="tg-031e">CAR09</td>
    <td class="tg-031e">Permitir controlar comentários das publicações</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">NEC06</td>
    <td class="tg-031e">CAR10</td>
    <td class="tg-031e">Indicar tipo de conteúdo nas publicações</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR11</td>
    <td class="tg-031e">Agrupar conteúdos do mesmo tipo</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">NEC07</td>
    <td class="tg-031e">CAR12</td>
    <td class="tg-031e">Permitir o cadastro de utilizadores</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR13</td>
    <td class="tg-031e">Identificar os perfis dos utilizadores</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR14</td>
    <td class="tg-031e">Convidar redatores</td>
  </tr>
  <tr>
    <td class="tg-031e">NEC08</td>
    <td class="tg-031e">CAR15</td>
    <td class="tg-031e">Permitir a alteração do padrão de design do blog</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">NEC09</td>
    <td class="tg-031e">CAR16</td>
    <td class="tg-031e">Permitir avaliação das denuncias do blog</td>
  </tr>
  <tr>
    <td class="tg-031e">CAR17</td>
    <td class="tg-031e">Obter relatórios de utilizadores e blogs</td>
  </tr>
</table>
Tabela 6 - Características do sistema

##6. Requisitos Funcionais
Todas as funcionalidade do sistema estão descritas nessa seção. A tabela 7 traz essas funcionalidades.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Indicador Características</th>
    <th class="tg-031e">Indicador Requisitos</th>
    <th class="tg-031e">Descrição</th>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR01</td>
    <td class="tg-031e">RF01</td>
    <td class="tg-031e">O sistema deve permitir a criação de blogs</td>
  </tr>
  <tr>
    <td class="tg-031e">RF02</td>
    <td class="tg-031e">O sistema deve permitir classificar o blog a partir do conteúdo a ser publicado</td>
  </tr>
  <tr>
    <td class="tg-031e">RF03</td>
    <td class="tg-031e">O sistema deve permitir a exclusão de um blog já criado</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR02</td>
    <td class="tg-031e">RF04</td>
    <td class="tg-031e">O sistema deve permitir a criação de uma publicação no blog</td>
  </tr>
  <tr>
    <td class="tg-031e">RF05</td>
    <td class="tg-031e">O sistema deve permitir a alteração de uma publicação no blog</td>
  </tr>
  <tr>
    <td class="tg-031e">RF06</td>
    <td class="tg-031e">O sistema deve permitir a exclusão de uma publicação no blog</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="4">CAR03</td>
    <td class="tg-031e">RF07</td>
    <td class="tg-031e">O sistema deve permitir que um leitor do blog submeta uma publicação colaborativa</td>
  </tr>
  <tr>
    <td class="tg-031e">RF08</td>
    <td class="tg-031e">O sistema deve permitir que um leitor do blog altere uma publicação colaborativa, desde que essa ainda não esteja aceita</td>
  </tr>
  <tr>
    <td class="tg-031e">RF09</td>
    <td class="tg-031e">O sistema deve permitir que um leitor do blog exclua uma publicação colaborativa, desde que essa ainda não esteja aceita</td>
  </tr>
<tr>
    <td class="tg-031e">RF10</td>
    <td class="tg-031e">O sistema deve permitir que um utilizador do blog visualize um blog e suas publicações já aceitas</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR04</td>
    <td class="tg-031e">RF11</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog que aceite uma publicação colaborativa</td>
  </tr>
  <tr>
    <td class="tg-031e">RF12</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog que recuse uma publicação colaborativa</td>
  </tr>
  <tr>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="4">CAR05</td>
    <td class="tg-031e">RF13</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog marcar como "gostei" uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF14</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog desfazer o "gostei" em uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF15</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog marcar como "não gostei" uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF16</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog desfazer o "não gostei" em uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR06</td>
    <td class="tg-031e">RF17</td>
    <td class="tg-031e">O sistema deve permitir ao utilizador do blog criar um comentário em uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF18</td>
    <td class="tg-031e">O sistema deve permitir ao utilizador do blog excluir seu comentário em uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF19</td>
    <td class="tg-031e">O sistema deve permitir ao utilizador do blog visualizar comentários em uma publicação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR07</td>
    <td class="tg-031e">RF20</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog denunciar um blog por meio de um formulário</td>
  </tr>
  <tr>
    <td class="tg-031e">RF21</td>
    <td class="tg-031e">O sistema deve permitir ao leitor do blog denunciar uma publicação de um blog por meio de um formulário</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR08</td>
    <td class="tg-031e">RF22</td>
    <td class="tg-031e">O sistema deve gerar relatórios referente a quantidade de usuários que acessaram o blog</td>
  </tr>
  <tr>
    <td class="tg-031e">RF23</td>
    <td class="tg-031e">O sistema deve gerar um ranking das publicações mais acessadas do blog</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR09</td>
    <td class="tg-031e">RF24</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog ter uma visualização geral de todos os comentários</td>
  </tr>
  <tr>
    <td class="tg-031e">RF25</td>
    <td class="tg-031e">O sistema deve permitir o dono do blog excluir um comentário</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR10</td>
    <td class="tg-031e">RF26</td>
    <td class="tg-031e">O sistema deve permitir a um autor categorizar sua publicação</td>
  </tr>
  <tr>
    <td class="tg-031e">RF27</td>
    <td class="tg-031e">O sistema deve permitir a um autor alterar a categoria de sua publicação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR11</td>
    <td class="tg-031e">RF28</td>
    <td class="tg-031e">O sistema deve permitir a visualização das publicações agrupadas pelo tipo de conteúdo</td>
  </tr>
  <tr>
    <td class="tg-031e">RF29</td>
    <td class="tg-031e">O sistema deve permitir a visualização das publicações agrupadas pela data de publicação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR12</td>
    <td class="tg-031e">RF30</td>
    <td class="tg-031e">O sistema deve permitir a criação de um perfil de utilizador</td>
  </tr>
  <tr>
    <td class="tg-031e">RF31</td>
    <td class="tg-031e">O sistema deve permitir ao utilizador alterar dados do seu perfil</td>
  </tr>
  <tr>
    <td class="tg-031e">RF32</td>
    <td class="tg-031e">O sistema deve permitir ao utilizador excluir seu perfil</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR13</td>
    <td class="tg-031e">RF33</td>
    <td class="tg-031e">O sistema deve permitir a um utilizador se identificar no site</td>
  </tr>
  <tr>
    <td class="tg-031e">RF34</td>
    <td class="tg-031e">O sistema deve restringir as ações de um utilizador de acordo com seu tipo</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR14</td>
    <td class="tg-031e">RF35</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog convidar novos redatores para o blog</td>
  </tr>
  <tr>
    <td class="tg-031e">RF36</td>
    <td class="tg-031e">O sistema deve permitir ao convidado aceitar ou recusar convite de redator</td>
  </tr>
  <tr>
    <td class="tg-031e">RF37</td>
    <td class="tg-031e">O sistema deve permitir ao redator realizar publicações sem necessidade de aprovação</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR15</td>
    <td class="tg-031e">RF38</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog exportar o padrão visual do blog</td>
  </tr>
  <tr>
    <td class="tg-031e">RF39</td>
    <td class="tg-031e">O sistema deve permitir ao dono do blog importar o padrão visual do blog</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="3">CAR16</td>
    <td class="tg-031e">RF40</td>
    <td class="tg-031e">O sistema deve permitir ao administrador do sistema visualizar denúncias</td>
  </tr>
  <tr>
    <td class="tg-031e">RF41</td>
    <td class="tg-031e">O sistema deve permitir excluir o blog denunciado</td>
  </tr>
  <tr>
    <td class="tg-031e">RF42</td>
    <td class="tg-031e">O sistema deve permitir excluir a denúncia do blog</td>
  </tr>
  <tr>
    <td class="tg-031e" rowspan="2">CAR17</td>
    <td class="tg-031e">RF43</td>
    <td class="tg-031e">O sistema deve permitir ao administrador visualizar relatórios referente a quantidade de usuários registrados no sistema</td>
  </tr>
  <tr>
    <td class="tg-031e">RF44</td>
    <td class="tg-031e">O sistema deve permitir ao administrador visualizar relatórios referente a quantidade de blogs registrados no sistema</td>
  </tr>
</table>
Tabela 7 - Requisitos funcionais.

###7. Outros Requisitos do Produto
Todos os outros requisitos do produto estão descritos no [Documento de Especificação Suplementar](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Especifica%C3%A7%C3%A3o-Suplementar).

###8. Referências
[1] Dhanasekar Dhandapani. **Applying the Fishbone diagram and Pareto principle to Domino**. Disponível em: <http://www.ibm.com/developerworks/lotus/library/fishbone/>. Acesso em: 23/05/15.

[2] **Visão (Projetos pequenos)**. Disponível em: <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_vision_sp.htm>. Acesso em 01/09/2015.

[3] **Papel: Implementador**. Disponível em: <http://www.funpar.ufpr.br:8080/rup/process/workers/wk_implm.htm>. Acesso em: 03/09/2015.

[4] **The Agile Unified Process**. Disponível em: <http://www.ambysoft.com/unifiedprocess/agileUP.html>. Acesso em 03/09/2015.