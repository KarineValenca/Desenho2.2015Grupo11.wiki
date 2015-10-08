# Representação da Arquitetura
Para o desenvolvimento do ConTributeBlog foi considerado o padrão arquitetural MVC(Model - View - Controller), que trás uma quebra na aplicação em três camadas, de modelo, de visualização e controladora.

[Imagem]
O controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais, na visão não é possível entender como é feita a geração da informação.

#Metas e restrições da Arquitetura

O ConTributeBlog tem por objetivo ser um sistema de blogs que permite aos usuários compartilhar conteúdos de forma colaborativa. Por isso, o sistema deverá ser web garantindo que qualquer pessoa com acesso a internet possa utilizar o sistema. Além disso, a arquitetura do sistema deve ser implementada de modo a permitir a evolução e manutenção do sistema.
	Abaixo, estão listados os requisitos que devem ser considerados para a arquitetura do sistema:
   1. **Segurança:** o sistema deve impedir que usuários não autorizados tenham acesso a dados e funcionalidades restritas. 
   1.  **Disponibilidade:** O sistema deverá estar disponível 24 horas por dia e 7 dias por semana.
   1.  **Suportabilidade:** O sistema deverá funcionar em navegadores web com html5.
   1.  **Implementação:** O sistema deverá ser um sistema web, implementado em java 8 e deve utilizar o Banco de dados relacional MySQL.

#Visão de Casos de Uso
Para definir os casos de uso que serão o foco em cada sprint do projeto, é necessário analisar as necessidades dos clientes e também buscar as funcionalidades que definem a arquitetura do software. O ConTributeBlog não possuí nenhum cliente, então para priorizar os casos de uso, o único atributo a ser considerado foi as funcionalidades que definem a arquitetura. 
	Para tanto, para a primeira sprint do projeto, o caso de uso priorizado foi o [Mater Perfil](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Especifica%C3%A7%C3%A3o-de-caso-de-uso---Manter-Perfil). As outras sprints seguirão a mesma lógica na escolha. Os planos iterativos podem ser encontrados nesse [aqui](https://github.com/KarineValenca/Desenho2.2015Grupo11/wiki/Planos-de-itera%C3%A7%C3%A3o)

1. #Visão Lógica
Nessa seção, está descrito os elementos de design que são importantes para a arquitetura do sistema. Está descrito a organização do projeto em pacotes lógicos.
1. 1.  ##Visão Geral
Como já dito anteriormente, a aplicação utiliza o padrão MVC(Model-View-Controller). Então, é possível organizar a aplicação em pacotes. A imagem abaixo, trás a arquitetura do sistema, as setas representam a comunicação entre os pacotes.



##Padrões de Projeto usados no projeto
* Singleton
* Data Access Object(DAO)
* GRASP







