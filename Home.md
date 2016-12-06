

TRABALHO 01

Trabalho desenvolvido durante a disciplina de BD

## 1. Sumário

COMPONENTES 

Monica Ferreira Silva Lopes

## 2. INTRODUÇÃO 

Este documento contém a especificação do projeto do SisMed , sistema  que será desenvolvido, para permitir  o controle e cadastro de medicações e usuários em uma farmácia em unidade de saúde pública por meio eletrônico.

##2.1 MOTIVAÇÃO

Partiu do fato que, todo esse processo  hoje e feito de forma manual e uma planilha de Excel impressa que é preenchida pelo funcionário para fins de controle de entrada e saída de medicações perdendo-se assim muito tempo ,havendo assim  um controle pouco seguro da entrada e saída dessas medicações no estoque da farmácia . Também não há nenhum meio de cadastro de usuários das farmácias das unidade básicas que permita controlar a saída dessas mesma medicações do estoque total .


## 3. MINI-MUNDO 

Com o avanço da tecnologia hoje em dia,se faz cada vez mais necessário o investimento em softwares para melhorar o desenvolvimento da própria empresa e também para agilizar o trabalho de muitos de seus empregados. Mas ainda há algumas empresas que não se adaptaram a essas tecnologias um exemplo dessas empresas são as prefeituras  que ainda não informatizou alguns de seus órgãos. Este sistema visa melhorar e agilizar o trabalho das farmácias das unidades básica de saúde, auxiliando o gerenciamento de controle de remédios a serem distribuídos nessas unidades.

## 3.1 O Processo.

Esse processo e feito manualmente,tendo como controle dessa retirada somente a entrega da receita medica contendo a quantidade de remédio(s) passado pelo médico da unidade, e que serão utilizados pelo paciente. A falta de controle da entrada e saída no estoque geral dessas medicações e nítida ,haja vista que o levantamento das medicações que deram entrada e saída na farmácia e feito de forma trimestral , com o fechamento da farmácia da unidade pra que seja inserido os dados em uma planilha de controle em formato de Excel e a baixa e arquivamento das receitas que deram entrada na unidade nesse mesmo período . 

O sistema servirá pra automatizar todo esse processo que hoje e feito manualmente , permitindo que todos esses dados sejam inseridos de forma rápida. 


## 4 RASCUNHOS BÁSICOS DA INTERFACE (MOCKUPS)


## 5. MODELO CONCEITUAL  (NOTAÇÃO ENTIDADE RELACIONAMENTO)

![](https://github.com/monicafsl/trab01/blob/master/Modelo%20conceitual%20final.png)


## 5.1 Validação do Modelo Conceitual

[Grupo01]: [Ana Rúbia]

[Grupo02]: [Carlos Guilherme  ] modelo validado


## 5.2 DECISÕES DE PROJETO

Optei por usar o esquema de herança suportado pelo postegree nas tabelas : administrativo /funcionário, pacientes/dependentes pois poderiam herdar os mesmo atributos.

Campo endereço: nesse projeto optei por um campo simples pois o paciente possui somente um endereço no cadastro.


## 5.3 DESCRIÇÃO DOS DADOS


7 MODELO FÍSICO

﻿-- Geração de Modelo físico
-- Sql ANSI 2003 - brModelo.


CREATE TABLE Remedios (
Nome_remedio Varchar (200),
Tipo Varchar(200),
N_Nota_fiscal Int,
Data_chegada Date,
Data_entrada Date,
Codigo_Unico Integer PRIMARY KEY
);

CREATE TABLE Lote (
N_lote_Caixa Int,
N_Lote_Remedio Int,
Codigo_Caixa Integer PRIMARY KEY
);
CREATE TABLE Tipo_medicações (
Paciente Varchar(40),
D_Saida Date,
Uso_continuo Char,
Tipo_Receita Char,
Nome_remedio Varchar(30) PRIMARY KEY
);
CREATE TABLE Enfermeira (
CRM VARCHAR(10) PRIMARY KEY,
N_funcional VARCHAR(10)
);
CREATE TABLE Administrativo (
Chefia_imediata VARCHAR(10),
N_funcional VARCHAR(10)
);
CREATE TABLE Relatórios (
Mes Date,
Nome_Medicação Varchar(30),
Data_entrada Date,
Quantid_Estoque Varchar(200),
Data_saida Date
);
CREATE TABLE Funcionario(
N_funcional VARCHAR(10) PRIMARY KEY,
Nome_func VARCHAR(10),
H_Trabalho VARCHAR(10),
Nome_remedio Varchar(30),
FOREIGN KEY(Nome_remedio) REFERENCES Tipo_medicações (Nome_remedio)
);
CREATE TABLE Documentos (
RG Char,
CPF char,
Num_certidao Char,
N_cartão_SUS Cahr,
PRIMARY KEY(CPF,N_cartão_SUS)
);
CREATE TABLE Cadastro_da_Família (
Codigo_Aréa Integer,
C_Família Integer PRIMARY KEY,
CRM VARCHAR(10),
FOREIGN KEY(CRM) REFERENCES Enfermeira(CRM)
);
CREATE TABLE Pacientes (
Nome VARCHAR(200)
);
CREATE TABLE Endereço (
P_referência Varcahr(40),
N_casa Int,
Cep Char,
Rua Varchar(30),
Municipio Char,
Bairro Char,
Codigo_Endereço Integer PRIMARY KEY
);
CREATE TABLE Dependentes (
Nome_dependente VARCHAR(50)
);
CREATE TABLE responsavel (
Codigo_Unico Integer,
FOREIGN KEY(Codigo_Unico) REFERENCES Nome_Medicações (Codigo_Unico)
);
CREATE TABLE Retira (
Nome_remedio Varchar(30),
FOREIGN KEY(Nome_remedio) REFERENCES Tipo_medicações (Nome_remedio)
);
CREATE TABLE Contem (
Codigo_Unico Integer,
Codigo_Caixa Integer,
FOREIGN KEY(Codigo_Unico) REFERENCES Nome_Medicações (Codigo_Unico),
FOREIGN KEY(Codigo_Caixa) REFERENCES Lote (Codigo_Caixa)
);

ALTER TABLE Enfermeira ADD FOREIGN KEY(N_funcional) REFERENCES Funcionario(N_funcional);
ALTER TABLE Administrativo ADD FOREIGN KEY(N_funcional) REFERENCES Funcionario(N_funcional)


8 INSERT APLICADO NAS TABELAS DO BANCO DE DADOS

Os inserts Que foram Utilizados para os dados foi escolha fictícia. Porem os dados ultilizados serão os mesmo recolhidos para fazer o cartão do Sus nas unidades de saúde.

8.1 DETALHAMENTO DAS INFORMAÇÕES

    Detalhamento sobre as informações e processo de obtenção ou geração dos dados.
  
a) Os dados para a criação dos campos das tabelas foram obtidos na unidade básica de  carapina e  na farmácia central em jacaraipe, Serra-ES .

b)Sim , nas tabelas pacientes ,dependentes .

c) As pesquisas  para fundamentação desse projeto foram feitas no site do Governo federal Seção Sus, Entrevistas nas unidades de saúde e livros sobre Banco de Dados. 

8.2 INCLUSÃO DO SCRIPT PARA CRIAÇÃO DE TABELA E INSERÇÃO DOS DADOS

    a) inclusão das instruções para criação das tabelas e estruturas de amazenamento do BD
    b) inclusão das instruções de inserção dos dados nas referidas tabelas
    c) inclusão das instruções para execução de outros procedimentos necessários


9 TABELAS E PRINCIPAIS CONSULTAS

9.1 CONSULTAS DAS TABELAS COM TODOS OS DADOS INSERIDOS

Select*from Pacientes 

![](https://github.com/monicafsl/trab01/blob/master/Pacientes%201.png)

Select*from Dependentes

![](https://github.com/monicafsl/trab01/blob/master/dependentes%202.png)

Select*from Documentos

![](https://github.com/monicafsl/trab01/blob/master/tabela%20documentos.png)

Select*from Remedios 

![](https://github.com/monicafsl/trab01/blob/master/tabela%20remedios.png)

Select*from Lote

![](https://github.com/monicafsl/trab01/blob/master/tabela%20lote.png)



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