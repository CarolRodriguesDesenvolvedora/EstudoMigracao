# Migracao
Repositório para estudos de Migração, na disciplina de Gerência de Configuração.

Trabalho 2 - Trunk based

Job 2 - Trunk based

Objetivo
Esse trabalho tem como objetivo aplicar conhecimentos adquiridos na matéria Gerência de Configuração do curso de Engenharia de Software.
Essa prática promoveu melhor absorsão dos assuntos vistos em aula. A execução da tarefa também promoveu conhecimentos sobre Trunk based e gerenciamentos dependências de banco de dados.

Objective
This work aims to apply knowledge acquired in the Configuration Management subject of Software Engineering courses.
This practice promoted better absorption of the topics discussed in class. Executing the task also promoted knowledge about Trunk based and database dependency management.

Materias Necessários

GitLab;
VsCode ou outra interface gráfica;
.Net;
Banco de Dados;


Obs
No trabalho foi realizado o banco de dados PostGree, caso haja preferência por outro é necessário alterar as configurações
do arquivo ContextoBancoDados.cs

Required Materials

GitLab;
VsCode or other graphical interface;
.Net;
Database;


Note
The PostGree database was used in the work, if there is a preference for another, it is necessary to change the settings
from the ContextoBancoDados.cs file

Para começar

Crie uma conta no GitLab;
Faça um fork ou clone o resposítorio;
Abra o cmd ou uma interface gráfica para poder trabalhar;
Para criar um projeto de console digitamos o comando dotnet new console no terminal;
Depois, usamos o comando dotnet tool install --global dotnet-ef para instalar o dotnet ef CLI, para possibilitar criar as migrações depois;
Arquivo de conexão: Arquivo ContextoBancoDados.cs;
Adicionar as dependências necessárias no Project.csproj;
Executar dotnet ef migrations add NomeDaMigracao [ Criar uma migração. Sempre que quiser uma nova alteração no banco de dados ];
Aplicar o comando dotnet ef database update [ Atualizar as migrações de banco de dados. Sempre que quiser efetivar no banco as mudanças ];
Realizar o commit e o push das novas implementações.


Getting started

Create an account on GitLab;
Fork or clone the repository;
Open cmd or a graphical interface to work;
To create a console project, type the dotnet new console command in the terminal;
Then, we use the command dotnet tool install --global dotnet-ef to install the dotnet ef CLI, to make it possible to create migrations later;
Connection file: ContextoBancoDados.cs file;
Add the necessary dependencies in Project.csproj;
Run dotnet ef migrations add MigrationName [ Create a migration. Whenever you want a new change in the database ];
Apply the dotnet ef database update command [ Update database migrations. Whenever you want to make changes to the bank ];
Commit and push new implementations.
