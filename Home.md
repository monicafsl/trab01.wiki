

TRABALHO 01

Trabalho desenvolvido durante a disciplina de BD

## 1. Sumário

COMPONENTES 

Monica Ferreira Silva Lopes

## 2. INTRODUÇÃO E MOTIVAÇÃO

Este documento contém a especificação do projeto do SisMed , sistema que  permitira o controle e cadastro de medicações e usuários em uma farmácia em unidade de saúde pública por meio eletrônico.
A motivação partiu do fato que, todo esse processo  hoje e feito de forma manual e uma planilha de Excel impressa que é preenchida pelo funcionário para fins de controle de entrada e saída de medicações perdendo-se assim muito tempo , e não permitindo assim  um controle muito seguro da entrada e saída dessas medicações no estoque da farmácia . Também não há nenhum meio de cadastro de usuários das farmácias das unidade básicas de saúde.


## 3. MINI-MUNDO 

Com o avanço da tecnologia hoje em dia,se faz cada vez mais necessário o investindo em softwares para melhorar o desenvolvimento da própria empresa e também para agilizar o trabalho de muitos de seus empregados. Mas ainda há algumas empresas que não se adaptaram a essas tecnologias. Este sistema visa melhorar e agilizar o trabalho da Prefeitura, auxiliando o gerenciamento de controle de remédios a serem distribuídos em suas unidades de saúde.

Hoje esse processo e feito manualmente,tendo como controle dessa retirada somente a entrega da receita medica contendo a quantidade de remédio(s) passado pelo médico da unidade, e que serão utilizados pelo paciente. A falta de controle da entrada e saída nesse período no estoque geral dessas medicações e nítida ,haja vista que o levantamento das medicações que deram entrada e saída na farmácia e feito de forma trimestral , com o fechamento da farmácia da unidade pra que seja inserido os dados em uma planilha de controle em formato de Excel e a baixa e arquivamento das receitas que deram entrada na unidade nesse mesmo período . 


## 4 RASCUNHOS BÁSICOS DA INTERFACE (MOCKUPS)

## 5. MODELO CONCEITUAL  (NOTAÇÃO ENTIDADE RELACIONAMENTO)

![](https://github.com/monicafsl/trab01/blob/master/modelo%20conceitual%20v04.jpg)


## 5.1 Validação do Modelo Conceitual

[Grupo01]: [Ana Rúbia]

[Grupo02]: [Carlos Guilherme  ] modelo validado


## 5.2 DECISÕES DE PROJETO

Optei por usar o esquema de herança suportado pelo postegree nas tabelas : administrativo /funcionário, pacientes/dependentes pois poderiam herdar os mesmo atributos.

Campo endereço: nesse projeto optei por um campo simples pois o paciente possui somente um endereço no cadastro.


## 5.3 DESCRIÇÃO DOS DADOS

[Tabela Medicações] 

N_Nota_fiscal: (campo onde será inserido o numero da nota fiscal da medicação.)

Data_chegada:  (campo onde será inserido a data de chegada da medicação na farmácia da UBS.)

Data_entrada:  (campo onde será inserido a data de entrada da medicação no estoque da farmácia da UBS.)

Código_Único:  (campo onde será inserido um código para identificação da medicação na farmácia da UBS.)


[Tabela Lote] 

N_lote _Caixa:   (campo onde será inserido o numero do lote contido na caixa da medicação.)

N_ Lote_ Remédio:(campo onde será inserido o numero do lote contido na cartela da medicação.)

Código_Caixa:    (campo onde será inserido o numero do código de identificação  contido na caixa da medicação.)


[Tabela Tipo medicações]
 
Paciente:       (campo onde será inserido o nome do paciente que irá retirar a medicação.)

D_Saída :       (campo onde será inserido a data da saída da medicação da farmácia da UBS.)

Uso continuo:   (campo onde será inserido se  a medicação que está sendo retirada e de uso continuo ou não (hiperdia, 
Diabetes , Asma ,etc).)

Receita :       (campo onde será inserido a cor da receita (Azul,Verde,Branca,rosa).)

Nome_remédio :  (campo onde será inserido o nome do remédio que está sendo retirado pelo paciente.)


[Tabela Enfermeira]
 
CRM :         (campo onde será inserido o número do CRM da Enfermeira de cada área.)

N_funcional : (campo onde será inserido o número funcional da enfermeira (Ciape).


[Tabela Administrativo]

Chefia_imediata :( campo onde será inserido, o nome do responsável pelo setor da farmácia )

N_funcional:     ( campo onde será inserido o número funcional desse responsável (Ciape).)


[Tabela Relatórios] 


Mês:           (campo onde será inserido o mês em que o relatório será gerado.)

Medicação:     (campo onde será inserido o nome da medicação.)

Data entrada:  (campo onde será inserido a data da entrada da medicação na farmácia da UBS.)

Quantidade_Estoque:  (campo onde será inserido a quantidade de medicação que se quer buscar no estoque.)

Data da saída:  (campo onde será inserido a data da saída da medicação na farmácia da UBS.)


[Tabela Funcionário]


N_funcional :  (campo onde será inserido o número funcional do funcionário da farmácia(Ciape).)

Nome_funcionário:   (campo onde será inserido o nome do funcionário da farmácia.)

H_Trabalho:   (campo onde será inserido o horário de trabalho do funcionário da farmácia.)

Nome_remédio:   (campo onde será inserido o nome do remédio que o  funcionário da farmácia irá cadastrar no sistema .)

7 MODELO FÍSICO

![](https://github.com/monicafsl/trab01/blob/master/modelo%20fisico%20pgadmin%20%20v04.txt)


8 INSERT APLICADO NAS TABELAS DO BANCO DE DADOS

8.1 DETALHAMENTO DAS INFORMAÇÕES

    Detalhamento sobre as informações e processo de obtenção ou geração dos dados.
  

Os dados para a formulação e execução desse projeto foram obtidos através de visitas e entrevistas aos funcionários da farmácia da UBS do bairro de carapina e da farmácia central em jacaraipe  , serra-ES .

    b) obtenção de códigos reutilizados

As pesquisas  para fundamentação desse projeto foram feitas na internet e livros sobre Banco de Dados. 

8.2 INCLUSÃO DO SCRIPT PARA CRIAÇÃO DE TABELA E INSERÇÃO DOS DADOS

    a) inclusão das instruções para criação das tabelas e estruturas de amazenamento do BD
    b) inclusão das instruções de inserção dos dados nas referidas tabelas
    c) inclusão das instruções para execução de outros procedimentos necessários
9 TABELAS E PRINCIPAIS CONSULTAS

9.1 CONSULTAS DAS TABELAS COM TODOS OS DADOS INSERIDOS

9.2 CONSULTAS DAS TABELAS COM FILTROS WHERE

9.3 CONSULTAS QUE USAM OPERADORES LÓGICOS, ARITMÉTICOS E CAMPOS RENOMEADOS

9.4 CONSULTAS QUE USAM OPERADORES LIKE

9.5 ATUALIZAÇÃO E EXCLUSÃO DE DADOS

9.6 CONSULTAS COM JUNÇÃO

9.7 CONSULTAS COM GROUP BY

9.8 CONSULTAS COM LEFT E RIGHT JOIN

9.9 CONSULTAS COM SELF JOIN E VIEW

9.10 SUBCONSULTAS

10 ATUALIZAÇÃO DA DOCUMENTAÇÃO DOS SLIDES

11 DIFICULDADES ENCONTRADAS PELO GRUPO

12 FORMATACAO NO GIT: https://help.github.com/articles/basic-writing-and-formatting-syntax/