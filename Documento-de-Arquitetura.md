###Histórico de Versão
**Data**|**Versão**|**Envolvidos**|**Descrição**
--------|----------|--------------|-------------
23/09|0.1|Karine, Leonardo, Murilo|Iniciação do documento; Criação da estrutura inicial do documento. Inserida seção 3 e 4.
30/09|0.2|João, Karine, Murilo|Criação da seção 2, 5,6,7 e 8. Refinamento Seções 3 e 4..
05/10|0.3|João|Refinamento das seções 5 e 6.
21/11|0.4|Karine e Murilo| Refinamento da visão lógica e visão da implantação.

#Documento de Arquitetura

A finalidade do Documento de Arquitetura é definir um modelo
arquitetural para ser aplicado ao desenvolvimento do sistema Contribute, bem como
reunir todas as informações necessárias ao controle das atividades de Arquitetura, oferecendo
uma visão macro dos requisitos arquiteturais e não funcionais para suportar. 

##Representação da Arquitetura
Para o desenvolvimento do ConTributeBlog foi considerado o padrão arquitetural MVC(Model - View - Controller), que trás uma quebra na aplicação em três camadas, de modelo, de visualização e controladora.



O controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais, na visão não é possível entender como é feita a geração da informação.

##Metas e restrições da Arquitetura

O ConTributeBlog tem por objetivo ser um sistema de blogs que permite aos usuários compartilhar conteúdos de forma colaborativa. Por isso, o sistema deverá ser web garantindo que qualquer pessoa com acesso a internet possa utilizar o sistema. Além disso, a arquitetura do sistema deve ser implementada de modo a permitir a evolução e manutenção do sistema.
	Abaixo, estão listados os requisitos que devem ser considerados para a arquitetura do sistema:
   1. **Segurança:** o sistema deve impedir que usuários não autorizados tenham acesso a dados e funcionalidades restritas. 
   1.  **Disponibilidade:** O sistema deverá estar disponível 24 horas por dia e 7 dias por semana.
   1.  **Suportabilidade:** O sistema deverá funcionar em navegadores web com html5.
   1.  **Implementação:** O sistema deverá ser um sistema web, implementado em [java](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#java) 8 e deve utilizar o Banco de dados relacional [MySQL](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#mysql).

#Visão de Casos de Uso
Para definir os [casos de uso](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Modelo-de-caso-de-uso#2-diagrama-de-caso-de-uso) que serão o foco em cada [sprint](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Gloss%C3%A1rio#sprint) do projeto, é necessário analisar as necessidades dos clientes e também buscar as funcionalidades que definem a arquitetura do software. O ConTributeBlog não possuí nenhum cliente, então para priorizar os [casos de uso](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Modelo-de-caso-de-uso#2-diagrama-de-caso-de-uso), o único atributo a ser considerado foi as funcionalidades que definem a arquitetura. 
	Para tanto, para a primeira sprint do projeto, o caso de uso priorizado foi o [Manter Perfil](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Especifica%C3%A7%C3%A3o-de-caso-de-uso---Manter-Perfil). As outras sprints seguirão a mesma lógica na escolha. Os planos iterativos podem ser encontrados nesse [aqui](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Planos-de-itera%C3%A7%C3%A3o).

#Visão Lógica
Nessa seção, está descrito os elementos de design que são importantes para a arquitetura do sistema. Está descrito a organização do projeto em pacotes lógicos.

![](http://i.imgur.com/A0tRlG9.png)

1. **Apresentação (WebContent):**
Contém as classes para cada um dos formulários que os atores usam para comunicar-se com o Sistema. 

1. **Aplicativo (Servlet):**
Contém classes para a funcionalidade de processamento principal dentro do sistema, controladoras de ações.  

1. **Domínio (Modelo):**
Contém pacotes com classes que fornecerão informações de modelos, e basicamente métodos GET e SET.

1. **Persistência (DAO):**
Contém classes que persistirão em objetos específicos dentro do sistema, gerenciamento de conteúdo empacotado.


##Visão Geral 
Como já dito anteriormente, a aplicação utiliza o padrão MVC(Model-View-Controller). Então, é possível organizar a aplicação em pacotes. A imagem abaixo, trás a arquitetura do sistema, as setas representam a comunicação entre os pacotes.

![](http://imageshack.com/a/img911/1876/sBROmN.png)

##Padrões de Projeto usados no projeto
* GRASP
* Data Access Object(DAO)
* Singleton
* Estrategy
* FabricMethod
* Mediator

Para visualizar a modelagem dos padrões gof acesse esse [link](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Modelagem-dos-padr%C3%B5es-de-projeto)


#Visão de Camadas
O sistema Contribute apresenta três camadas de aplicação que são desenvolvidas com essa arquitetura, são elas:

1. **Camada View:** Camada onde encontramos todas representações visuais, onde o usuário atua diretamente.
1. **Camada Controller:** Contém todas as regras de negócio do sistema.Essa camada conterá as interações necessárias para integrar a camada de negocio com a camada de Apresentação.
1. **Camada Model/Persistence:** Essa camada conterá todas as interações necessárias para integrar o banco de dados com os objetos de negocio, e separar todo tipo de SQL ou linguagens padrões de banco de dados, da camada de negocio. Padrão de Projeto utilizado (Singleton, Data Access Object).

![](http://imageshack.com/a/img631/2024/mVz74T.png)

##Tecnologias Adotadas
1. **Camada View:** JSP, CSS, JavaScript, Bootstraap.
1. **Camada Controller:** Modelo de classes Java, onde suas funções serão implementadas de acordo com as regras de negócio. Uso das tecnologia Java de Servlet 3.0 com Notations.
1. **Camada de Model/Persistence:** JDBC para o MySQL, assim como o uso do DAO (Data Access Object).

#Visão de Implantação
O ContributeBlog é uma aplicações web, portanto necessita estar posicionado em um servidor que possa responder as requisições de outras máquinas no acesso ao software. Portanto obedecerá a regra cliente/servidor, além disso o servidor participa estabelecendo a comunicação com uma base de dados Apache. Essa comunicação é feita através da linguagem SQL, que já é um padrão de uso da equipe durante desenvolvimentos e o padrão escolhido na definição arquitetural.

A imagem abaixo apresenta a visão da implantação:
![](http://3.bp.blogspot.com/-Kr14EIPRycc/VlC42ftK4CI/AAAAAAAAAI4/4x7822GZgUM/s1600/Diagrama%2Bde%2Bimplantacao.png)

#Visão de Implementação
Essa seção fornece uma visão geral do modelo de implementação e da organização em termos de componentes do sistema.
###Visão Geral
O [diagrama de classes](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Modelo-de-classe#3-diagramas-de-classe) auxilia a visualização das classes existentes no sistema, seus atributos e seu métodos. A partir dele, também é visível o relacionamento entre as classes e também a cardinalidade entre elas. O diagrama de classes foi desenvolvido no documento de modelo de classes e pode ser acessado [aqui](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Modelo-de-classe#3-diagramas-de-classe).

#Visão de Dados
Essa seção fornece uma visão geral do modelo de dados.
![](http://i.imgur.com/eMPmO0P.png)