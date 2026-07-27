nome
idade 
peso
altura
gênero
nacionalidade

contêiner-pessoas
contêiner- jogos

navio- conteiners

banco de dados (navio) - cadastro
tabela (pessoas) - registro

---
var é valor fixo (ex:caractere 216

isa - 3 caracteres

ele ocupa todos (

---
varchar ocupa menos, só o necessário
---
int (inteiro)
ocupa 11

## exemplo de criacao de banco de dados e tabela

create database cadastro;
use cadastro;

create table pessoas(

nome varchar (30),

idade int (11),

genero char (1),

altura float,

peso float,

nacionalidade varchar (30)

---
drop table pessoas;

drop database cadastro; (ambos apagam os dados da tabela/banco de dados, sempre fazer backup do banco de dados)

create database cadastro
default character set utf8
default collate utf8_general_ci;

use cadastro;

 create table pessoas (
nome varchar (50) not null,
nascimento date, 
genero enum ('f', 'm', 'o'),
peso decimal (5,2), 
altura decimal (3,2),
nacionalidade varchar (30) default 'Brasileiro'
) default charset utf8;

describe pessoas; (tem algum  erro)








create database cadastro; /*criar banco*/
use cadastro; /*selecionar o banco*/

create table pessoas(  /*criar tabela*/
nome varchar(30),
idade int(11),
sexo char(1),
peso float,
altura float,  
nacionalidade varchar(30)
); 

describe pessoas; /*estrutura da tabela*/

drop table pessoas; /*apaga tabela*/
drop database cadastro; /*apaga todo o banco*/

/*------------------------------------
Melorando a estrutura do Banco de dados*/

create database cadastro
default character set utf8
default collate utf8_general_ci;

use cadastro;

 create database cadastro
default character set utf8
default collate utf8_general_ci;

use cadastro;
