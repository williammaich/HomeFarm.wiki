![Senac logo](https://user-images.githubusercontent.com/22719369/29275550-e614a5be-80e1-11e7-8696-9ab7259a2255.jpg) 

***

  **Disciplina:** TCC    
  **Professor:** Me. Ângelo Gonçalves da Luz     
  **Orientador:** Dr. Paulo Roberto Gomes Luzzardi    
  **Discente:** William Maich Kolosque
  
***


## HomeFarm - Gerenciamento de Animais do Campo    

## Motivação/Justificativa  

A motivação para o desenvolvimento deste sistema é facilitar a vida do homem do campo, permitindo assim que este comece a utilizar novas ferramentas, diminuindo o uso de papéis e também sendo uma forma de organizar e controlar os custos, gerenciar seus animais de forma mais fina. Hoje no campo muitos produtores e criadores têm muitos dados de seus animais em papel e/ou agendas, e muitos nem tem esse controle, por isso a criação deste sistema será uma forma de centralizar esses cadastros e gerenciar de forma melhor, tendo uma noção maior de seus gastos e de uma forma mais simples para diminuir seus custos. Uma forma para centralizar essas informações é através da criação de um sistema onde ele cadastre esses animais e gerencie, e que exiba relatórios de lucros para assim facilitar os controles e gerir melhor sua fazenda.
 
  

## Objetivo Geral  
O trabalho tem por objetivo geral desenvolver um sistema para gerenciar animais, assim incentivando ao homem do campo a utilização de novas ferramentas administrativas e tecnologias para facilitar a sua vida. O sistema permite fazer cadastros de animais, controle de gastos e estoque, controle com vacinações, controle de doenças, gerar relatórios de rendimento. 

## Objetivos Específicos  

A seguir serão apresentados os objetivos específicos necessários ao desenvolvimento
da aplicação:  

* Estudar as linguagens de programação utilizadas no projeto  
* Estudar o dia a dia do homem do campo
* Estudar trabalhos e sistemas semelhantes 
* Elaborar levantamento de requisitos  
* Elaborar diagrama ER  
* Elaborar diagrama de casos de uso  
* Layout do sistema  
* Desenvolvimento de CRUD's  
* Desenvolver o sistema  

## Tecnologias

As tecnologias utilizadas no projeto são:

 * C#
 * Mysql 
 * IDE Visual studio
 * Xampp


## Requisitos  
A seguir serão apresentados os Requisitos Funcionais e os Requisitos Não-Funcionais. Os seguintes requisitos foram levantados com a técnica de observação da rotina e entre conversas com pessoas que trabalham no campo para saber sobre suas necessidades.  

### Requisitos Funcionais  

**[RF 01] Gerenciar Animais (Criar, editar, excluir)**       
 O gerenciamento de animais de uma forma geral é o cadastro desses animais. onde podemos editar, cadastrar novos e excluir os registros desses animais, terá como campos tipo, nome, código, raça, nome da mãe, nome do pai, peso e sexo.
    
**[RF 02] Gerenciamento de prenhes (data que foi coberta, estimativa de nascimento)**  
 O gerenciamento de prenhes é uma forma para termos o controle de quando o animal foi coberto e também ter uma estimativa de quando irá dar cria. Terá campos como data que foi coberta e estimativa de nascimento.
 
**[RF 03] Gerenciar Vacinas (Criar, editar, excluir)**  
 O gerenciamento de vacinas será um controle de vacinas que os animais tomaram e doses, terá campos para o tipo de vacina a data de vencimento e uma descrição de para que essa vacina serve.
       
**[RF 04] Controle de Doenças**    
 Uma forma de saber quais doenças o animal já teve, alguns sintomas e qual medicamento foi utilizado.
  
**[RF 05] Controle de Baixas**  
 O controle de baixas pode ser visto de duas formas uma como um indicativo que certo animal morreu e qual a doença que matou, e outra forma os animais que foram vendidos e para onde foi vendido.
   
**[RF 06] Gerar relatórios de lucratividade**  
 Os relatórios de lucratividade são relatórios de quanto se lucra com esses animais, será demonstrado na forma de gráficos.
                                                                            
**[RF 07] Gerar relatórios de produção**    
 Os relatórios de produção serão demonstrado na forma de gráficos e será mostrado qual o rendimento desses animais e comparativos de quais que produzem mais. 
                                                                                       
**[RF 08] Gerenciar estoque (Criar, editar, excluir)**  
O gerenciamento de estoque será para cadastrar o que se tem de alimento e poder controlar melhor esse estoque e ter uma estimativa de tempo e duração desse alimento. 
  
**[RF 09] Realizar controle de estoque**    
O controle de estoque será para ver a validade do que se tem em estoque e ter avisos de quando está baixo.
      
**[RF 10] Gerar relatórios de estoque**        
Os relatórios de estoque será para mostrar o quanto está sendo consumido e o que está mais sendo gasto em um mês.

**[RF 11] Gerenciar Fazendas (Criar, editar, excluir)**  
O gerenciamento de fazenda será um cadastro dos locais onde estão os animais e poderá ter mais de uma fazenda para um mesmo proprietário. Terá campos como pais, estado, cidade, CEP, endereço, número e campos não obrigatórios para preenchimento será hectares e quantidades de animais.
  
**[RF 12] Gerenciar Usuários (Criar, editar, excluir)**  
O gerenciamento de usuário é um cadastro de usuário, nele podemos cadastrar por nome, idade, sexo, Email, senha, telefone, endereço e nível de acesso. O nível de acesso é para saber se é o produtor ou o funcionário. Pois o funcionário terá algumas limitações e não poderá fazer qualquer coisa no sistema.

### Requisitos não Funcionais  

**[RNF 01] Sistema Desktop**  
 O sistema funcionara em desktop independente de rede de internet.

**[RNF 02] Sistema Operacional Windows**
 O Sistema rodará no sistema operacional windows apartir das versões do windows 7 até as mais atuais.

**[RNF 03] Apenas o Proprietário pode gerar e visualizar relatórios**    
 Os relátórios serão apenas gerados e vistos pelo proprietário, pois o funcionário pode agir de má fé e fazer algumas alterações.
   
**[RNF 04] O proprietário e os funcinários podem fazer cadastro de animais**    
 Os cadastros podem ser feito por ambos usuários. 
   
**[RNF 05] Proprietário pode fazer controle de estoque**   
 O proprietário pode fazer controle de estoque pois assim pode ter um controle de quanto está sendo consumido. O funcionário apenas recebe notificações de falta de determinado alimento.
  
**[RNF 06] Realizar log de todos os usuários**    
 Os logs de usuário para saber se os funcionários estão utilizando o sistema.

## Diagrama casos de uso

A seguir, é apresentado o Diagrama de Casos de Usos do sistema proposto:

![casos de uso homefarm](https://user-images.githubusercontent.com/22719369/39483897-412afff4-4d4a-11e8-89b2-90ef8f3d772c.png)

[Zoom](https://www.dropbox.com/s/3wkfhtihkdu9olv/casos%20de%20uso%20homefarm.png?dl=0)

## Diagrama ER

A seguir, é apresentado o Diagrama ER do sistema proposto:

![bdhomefarm](https://user-images.githubusercontent.com/22719369/39544334-20b25f6c-4e24-11e8-95e8-e3fcc6cb85cc.png)

[Zoom](https://www.dropbox.com/s/n5fgphyyiszzaq9/bdhomefarm.png?dl=0)

**Tabelas**

**Tabela Propriedades:**
Na tabela propriedade temos todos os campos para localizar uma determinada propriedade onde cada usuário(gerenciador) pode ter mais de uma propriedade.

**Tabela Usuário:**
Na tabela usuário temos onde vai ser colocado o login para ter acesso ao sistema e onde temos um campo para por quem é administrador ou não.

**Tabela Animais:**
Na tabela animais é feito o cadastro dos animais desde nome ao tipo desse determinado animal.

**Tabela Raça:**
Na tabela raça é onde determinamos a raça de cada animal.

**Tabelas Ovino, Bovino, Suíno e Equino:**
Tabelas referente aos tipos de animais.

**Tabela Medicamento:**
Tabela referente aos medicamentos em estoque e aplicação em animais.

**Tabela Aplicação de Medicamento:**
Tabela referente a aplicação de medicamento em animais e quem aplicou.

**Tabela Ração:**
Tabela referente a quantidade de ração em estoque.

## Cronograma

A seguir, é apresentado o Cronograma do sistema proposto:

| Atividade | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|:-------------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Estudar linguagens| X   |  X |    o  |     o  | o    |  o  |  o  |  o   |   o |    o  |
|Estudar rotinas do homem do campo|   X  |  X  |    o  |     o  |   o  |      |      |       |      |       |
|Estudar sistemas semelhantes| X  |  X  |    o  |     o  |   o  |      |      |       |      |       |
|Levantamento de requisitos|  X     |  X   |      |       |      |      |      |       |      |       |
|Elaborar ER|  X   |  X    |    o  |      |     |    |      |       |      |       |
|Elaborar diagrama de casos de uso| X    |  X  |    o |    o   |   o   |      |      |       |      |       |
|Desenvolver Layout do sistema| X     |  X    |    o  |     o  | o     |      |      |       |      |       |
|Desenvolver CRUDs| X   |  X  |   o  |     o  | o     |     |    |       |      |       |
|Desenvolver Artigo|      |      |      |       | o     |     o |  o    |   o    |   o   |    o   |
|Desenvolver Sistema|  X  |  X  |   o  |     o  | o     |   o  |   o |    o   |    o  |     o  |

## Legenda 

 X - Tarefas Prontas   
 o - Tarefas a fazer 