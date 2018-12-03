![Senac logo](https://user-images.githubusercontent.com/22719369/29275550-e614a5be-80e1-11e7-8696-9ab7259a2255.jpg) 

***

  **Disciplina:** TCC    
  **Professor:** Me. Ângelo Gonçalves da Luz     
  **Orientador:** Dr. Paulo Roberto Gomes Luzzardi    
  **Discente:** William Maich Kolosque
  
***


## HomeFarm - Gerenciamento de Animais do Campo    

## Motivação/Justificativa  

A motivação para o desenvolvimento deste sistema é facilitar a vida do homem do campo, permitindo assim que este comece a utilizar novas ferramentas, diminuindo o uso de papéis, e, também sendo uma forma de organizar e controlar os custos, gerenciar seus animais de forma mais fina. Hoje no campo muitos produtores e criadores têm muitos dados de seus animais em papel e/ou agendas, e muitos nem tem esse controle, por isso a criação deste sistema será uma forma de centralizar esses cadastros e gerenciar de forma melhor, tendo uma noção maior de seus gastos e de uma forma mais simples para diminuir seus custos. Uma forma para centralizar essas informações é através da criação de um sistema onde ele cadastre esses animais e gerencie, e que exiba relatórios de lucros para assim facilitar os controles e gerir melhor sua fazenda.
 
  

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

**[RF 01] Gerenciar Animais (Criar, editar, excluir)**  **V**        
 O gerenciamento de animais, de uma forma geral, é o cadastro desses animais. Onde podemos editar, cadastrar novos e excluir os registros desses animais. Terá campos camo: tipo, nome, código, raça, nome da mãe, nome do pai, peso e sexo.
    
**[RF 02] Gerenciamento de prenhes (data que foi coberta, estimativa de nascimento)**  **V**    
 O gerenciamento de prenhes é uma forma para termos o controle de quando o animal foi coberto e, também, termos uma estimativa de quando irá dar cria. Terá campos como data que foi coberta e estimativa de nascimento.
 
**[RF 03] Gerenciar Vacinas (Criar, editar, excluir)**  **V**  
 O gerenciamento de vacinas será um controle de vacinas que os animais tomaram e doses, terá campos para o tipo de vacina a data de vencimento e uma descrição de para que essa vacina serve.
       
**[RF 04] Controle de Doenças**    
 Uma forma de saber quais doenças o animal já teve, alguns sintomas e qual medicamento foi utilizado.
  
**[RF 05] Controle de Baixas**  **V**  
 O controle de baixas pode ser visto de duas formas uma como um indicativo que certo animal morreu e qual a doença que matou, e outra forma os animais que foram vendidos e para onde foi vendido.
   
**[RF 06] Gerar relatórios de lucratividade**   **V**   
 Os relatórios de lucratividade são relatórios de quanto se lucra com esses animais, será demonstrado na forma de gráficos.
                                                                            
**[RF 07] Gerar relatórios de produção**  **V**    
 Os relatórios de produção serão demonstrado na forma de gráficos e será mostrado qual o rendimento desses animais e comparativos de quais que produzem mais. 
                                                                                       
**[RF 08] Gerenciar estoque (Criar, editar, excluir)**  **V**  
O gerenciamento de estoque será para cadastrar o que se tem de alimento e poder controlar melhor esse estoque e ter uma estimativa de tempo e duração desse alimento. 
  
**[RF 09] Realizar controle de estoque** **V**     
O controle de estoque será para ver a validade do que se tem em estoque e ter avisos de quando está baixo.
      
**[RF 10] Gerar relatórios de estoque**  **V**        
Os relatórios de estoque será para mostrar o quanto está sendo consumido e o que está mais sendo gasto em um mês.

**[RF 11] Gerenciar Fazendas (Criar, editar, excluir)**  **V**  
O gerenciamento de fazenda será um cadastro dos locais onde estão os animais e poderá ter mais de uma fazenda para um mesmo proprietário. Terá campos como pais, estado, cidade, CEP, endereço, número e campos não obrigatórios para preenchimento será hectares e quantidades de animais.
  
**[RF 12] Gerenciar Usuários (Criar, editar, excluir)**  **V**  
O gerenciamento de usuário é um cadastro de usuário, nele podemos cadastrar por nome, idade, sexo, E-mail, senha, telefone, endereço e nível de acesso. O nível de acesso é para saber se é o produtor ou o funcionário. Pois o funcionário terá algumas limitações e não poderá fazer qualquer coisa no sistema.

**V** - Itens concluídos. 

### Requisitos não Funcionais  

**[RNF 01] Sistema Desktop**  
 O sistema funcionará em desktop independente de rede de internet.

**[RNF 02] Sistema Operacional Windows**
 O Sistema rodará no sistema operacional Windows a partir das versões do Windows 7 até as mais atuais.

**[RNF 03] Apenas o Proprietário pode gerar e visualizar relatórios**    
 Os relatórios serão apenas gerados e vistos pelo proprietário, pois o funcionário pode agir de má fé e fazer algumas alterações.
   
**[RNF 04] O proprietário e os funcinarios podem fazer cadastro de animais**    
 Os cadastros podem ser feitos por ambos usuários. 
   
**[RNF 05] Proprietário pode fazer controle de estoque**   
 O proprietário pode fazer controle de estoque pois assim pode ter um controle de quanto está sendo consumido. O funcionário apenas recebe notificações de falta de determinado alimento.
  
**[RNF 06] Realizar log de todos os usuários**    
 Os logs de usuário para saber se os funcionários estão utilizando o sistema.

## Diagrama casos de uso

A seguir, é apresentado o Diagrama de Casos de Usos do sistema proposto:

![casos de uso homefarm](https://user-images.githubusercontent.com/22719369/45255016-d6149580-b357-11e8-94d5-9a9dc4eafd61.png)

[Zoom](https://www.dropbox.com/s/l6smvaemf3cohhg/casos%20de%20uso%20homefarm.png?dl=0)

## Diagrama ER

A seguir, é apresentado o Diagrama ER do sistema proposto:

![banco03-12](https://user-images.githubusercontent.com/22719369/49376208-aaead980-f6ed-11e8-9611-3ccc2f65f995.png)


[Zoom](https://photos.app.goo.gl/TCFSP41xXsWkeo3N9)

**Tabelas**

**Tabela Propriedade:**
Na tabela propriedade temos todos os campos para localizar uma determinada propriedade onde cada usuário(gerenciador) pode ter mais de uma propriedade.

**Tabela Usuário:**
Na tabela usuário temos onde vai ser colocado o login para ter acesso ao sistema e um campo para por quem é administrador ou não.

**Tabela Animal:**
Na tabela animais é feito o cadastro dos animais desde nome ao tipo desse determinado animal.

**Tabelas Ovino, Bovino, Suíno e Equino:**
Tabelas referente aos tipos de animais.

**Tabela Medicamento:**
Tabela referente aos medicamentos em estoque e aplicação em animais.

**Tabela Aplicação de Medicamento:**
Tabela referente à aplicação de medicamento em animais e quem aplicou.

**Tabela Ração:**
Tabela referente à quantidade de ração em estoque.

**Tabela Raça:**
Tabela para cadastro das raças.

**Tabela Produção:**
Utilizada para salvar dados da produção dos animais.

**Tabela Lote:**
Serve para salvar dados dos lotes de medicamentos e de ração.

## Cronograma

A seguir, é apresentado o Cronograma do sistema proposto:

| Atividade | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|:-------------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Estudar linguagens| X   |  X |    X |    X   |     |    |    |     |    |      |
|Estudar rotinas do homem do campo|   X  |  X  |    X  |       |     |      |      |       |      |       |
|Estudar sistemas semelhantes| X  |  X  |    X  |    X   |     |      |      |       |      |       |
|Levantamento de requisitos|  X     |  X   |      |       |      |      |      |       |      |       |
|Elaborar ER|  X   |  X    |    X  |    X  |     |    |      |       |      |       |
|Elaborar diagrama de casos de uso| X    |  X  |    X |      |      |      |      |       |      |       |
|Desenvolver Layout do sistema| X     |  X    |    X  |     X  | X     |      |      |       |      |       |
|Desenvolver CRUDs| X   |  X  |   X  |     X | X     |   X  |    |       |      |       |
|Desenvolver Artigo|      |      |      |       | X     |     X |  X    |   X    |   X   |    X   |
|Desenvolver Sistema|  X  |  X  |   X  |     X  | X     |   X  |   X |    X |    X  |     X  |

## Legenda 

 X - Tarefas Prontas   
 o - Tarefas a fazer 


## Layout do sistema

Na imagem 1.0 temos a apresentação da tela de login onde o usuário pode fazer seu registro caso não tenha, recuperar senha, e logar no sistema.

Antiga

![01](https://user-images.githubusercontent.com/22719369/42008498-3da7eac4-7a5c-11e8-8559-122f94b5a0d2.png)
1.0 Tela de Login

Nova
![login](https://user-images.githubusercontent.com/22719369/45912153-760bfd80-bdf3-11e8-8f7f-e6882e1fc598.png)


Na imagem 1.1 temos a tela de registro onde o usuário pode fazer o seu primeiro registro no sistema.

Antiga

![02](https://user-images.githubusercontent.com/22719369/42008525-61c901f4-7a5c-11e8-8d39-994e9d7951d0.png)
1.1 Tela de Registro

Nova

![registro](https://user-images.githubusercontent.com/22719369/45912177-b3708b00-bdf3-11e8-99b0-bb31fe6faf7b.png)

Antiga
![03](https://user-images.githubusercontent.com/22719369/42008548-7b48d956-7a5c-11e8-88ea-062d7371e853.png)
1.2 Tela de Cadastros de Animais

Nova
![cadastros](https://user-images.githubusercontent.com/22719369/45912187-d26f1d00-bdf3-11e8-96cd-f193ba566d03.png)
![cadastro de animais](https://user-images.githubusercontent.com/22719369/45912189-d307b380-bdf3-11e8-9b63-be9183e869b0.png)

Na imagem 1.3 temos a tela de cadastro de usuários aqui podemos definir se o usuário é administrador do sistema ou apenas um funcionário.

![04](https://user-images.githubusercontent.com/22719369/42008569-9b42237a-7a5c-11e8-9a17-7829f95c02e4.png)
1.3 Tela de Cadastros de Usuários

Na imagem 1.4 temos a tela de listagem de animais do tipo bovino, ela traz todos os registros do tipo bovino.

![05](https://user-images.githubusercontent.com/22719369/42008590-c21cde22-7a5c-11e8-9c98-9cf468276e2e.png)
1.4 Tela de Listagem de Animais Bovinos

Antiga 
Na imagem 1.5 temos a tela de listagem de animais do tipo equino, ela traz todos os registros do tipo equino.

![06](https://user-images.githubusercontent.com/22719369/42008602-d80c5866-7a5c-11e8-9206-47c510e98b60.png)
1.5 Tela de Listagem de Animais Equinos

Nova


![listagem](https://user-images.githubusercontent.com/22719369/45912202-ea46a100-bdf3-11e8-8c17-c6e400a28d6a.png)


Tela Menu Principal

![menuprincipal](https://user-images.githubusercontent.com/22719369/45912207-04807f00-bdf4-11e8-80ab-c8e49fd85271.png)


## Sistemas Similares

Após pesquisas feitas, foram encontrados alguns sistemas como referência: o [Perfarm](https://www.perfarm.com/) sistema gratuito para gerir e controlar os gastos do campo e o _**Uboi**_, aplicativo que ajuda na compra e venda de animais.
O _**Perfarm**_ é uma ferramenta bem completa com plano gratuito para uso, nesta ferramenta o proprietário é capaz de gerir seu negócio com mais facilidade e tranquilidade, onde pode usar um _smartphone_ para determinadas tarefas. Porém, o foco maior do _Perfam_ é o lucro, ou seja, não é um foco maior no rebanho e nos animais e sim uma forma mais financeira de gerir. 


## Referências

* Wagner, B. (2015). Disponível em:
<https://docs.microsoft.com/pt-br/dotnet/csharp/gettingstarded/introduction-to-the-cshrp-language-and-the-net-framework>Acesso em 05-05-2018

* Microsoft. Disponível em:
<https://docs.microsoft.com/pt-br/dotnet/csharp/language-reference/keywords/bool> Acesso em 06-04-2018

* Microsoft. Disponível em:
<https://docs.microsoft.com/pt-br/dotnet/csharp/language-reference/keywords/reference-tables-for-types>Acesso em 06-04-2018

* Microsoft, Develop network. Disponível em:
<https://msdn.microsoft.com/pt-BR/library/hbsty6z7.aspx> Acesso em 10-05-2018

* Perfarm. Disponível em:
<https://www.perfarm.com/> Acessado em 21-03-2018
