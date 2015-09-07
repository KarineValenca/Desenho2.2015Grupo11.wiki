# Especificação suplementar

###_ConTributeBlog_

###Histórico de Versão
**Data**|**Versão**|**Envolvidos**|**Descrição**
--------|----------|--------------|-------------
03/09|0.1|João Henrique, Karine, Murilo|Criada estrutura inicial do documento, adicionado itens 1, 3.1, 3.2
03/09|0.2|Karine|Adicionado item 2.1, 2.2, 2.3, 2.4, 4.1, 4.2, 4.3, 4.4
04/09|0.3|Karine, Murilo|Adicionado item 3.1, 3.2, 3.3, 5.1, 5.2, 5.3, 6.1,  8.1, 8.2
05/09|0.4|João, Karine|Atualizado item 6.1, adicionado item 6.2
07/09|0.5|João|Adicionado item 8.1, 8.2, 8.3, 8.4, 9.1, 9.2

##1. Introdução
Este documento contém a Especificação Suplementar do projeto **ConTributeBlog** realizado na disciplina de Desenho de Software. Englobando os requisitos de sistema que não foram capturados nos casos de uso.

##2. Funcionalidade
Nessa seção, estão descritos os requisitos de funcionalidade que não foram expressos nos casos de uso. 
###2.1 Requisito de Funcionalidade 01
O sistema deve impedir que usuários não autorizados tenham acesso a dados e funcionalidades restritas.
    
###2.2 Requisito de Funcionalidade 02
As senhas digitadas no sistema devem ser criptografadas.

###2.3 Requisito de Funcionalidade 03
As senhas digitadas no sistema devem ser mascaradas.

###2.4 Requisito de Funcionalidade 04
   A sessão de um usuário deve ser suspensa quando o _logoff_ é requisitado ou quando o navegador de internet é fechado.
    
##3. Usabilidade
Estão descritos todos os requisitos que representam os aspectos de interface com o usuário nessa seção[1].
###3.1 Requisito de Usabilidade 01
O sistema deve ser fácil de aprender, de modo que o utilizador consiga utilizar todo o sistema em 48 horas de uso.

###3.2 Requisito de Usabilidade 02
O sistema deve permitir ao utilizador fazer uma publicação com menos de 5 cliques.

###3.3 Requisito de Usabilidade 03 
O sistema deverá ter ícones intuitivos que direcionem o uso do usuário nele. 

##4. Confiabilidade
Nessa seção, estão todos os requisitos que representam os aspectos de integridade, conformidade e inter-operabilidade do sistema[2].
###4.1 Requisito de Confiabilidade 01
O sistema deverá estar disponível 24 horas por dia e 7 dias por semana.

###4.2 Requisito de Confiabilidade 02
O tempo médio entre falhas deve ser superior a 48 horas.

###4.3 Requisito de Confiabilidade 03
O tempo médio para reparo deve ser inferior a 24 horas.

###4.4 Requisito de Confiabilidade 04
Os dados numéricos apresentados pelo sistema devem ter até 2 casas decimais de precisão.

###4.5 Requisito de Confiabilidade 05
O sistema deve prever ações inesperadas dos utilizadores.

 
##5. Desempenho
Todos os aspectos de capacidade de carga e disponibilidade do sistema do sistema estão descritos nessa seção[2].
###5.1 Requisito de Desempenho 01
O tempo de resposta das consultas não deve ultrapassar 5 segundos.

###5.2 Requisito de Desempenho 02
As páginas deverão ser carregadas em até 1 segundo, considerando uma conexão de 100 MB/s.

###5.3 Requisito de Desempenho 03
O sistema deve suportar 1000 usuários simultâneos, e deve ser possível aumentar esse número, caso necessário.

##6. Suportabilidade
Nessa seção, estão descritos todos os aspectos de compatibilidade do sistema e manutenibilidade do sistema.
###6.1 Requisito de suportabilidade 01
O sistema deve ser compatível com os seguintes browsers:

Browsers|A partir da versão
--------|------------------
Google Chrome|26
Mozilla Firefox|28
Internet Explorer|9
Safari|5.0
Microsoft Edge|Primeira versão

###6.2 Requisito de suportabilidade 02
O sistema deverá ser implantado seguindo o style guide de desenvolvimento próprio da google, encontrado em https://google.github.io/styleguide/javaguide.html.

Essa utilização tem como o principal objetivo a utilização padrões para facilitar uma eventual manutenção e evolução do código.
