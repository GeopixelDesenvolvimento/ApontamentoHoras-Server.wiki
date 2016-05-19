Banco de dados utilizado Mysql

Criar o banco de dados MySQL executando o seguinte comando:

`CREATE DATABASES apontamentogeopx;`

Após a criação do banco será necessário a criação das tabelas abaixo:


     CREATE TABLE Atividade(

     Id_Atividade NOT NULL, int,

     Atividade NOT, NULL,VARCHER (255));`


     CREATE TABLE Projeto(

     Id_Atividade NOT NULL, int,

     Atividade NOT, NULL,VARCHER (255));`



    CREATE TABLE Sessao(

    Id_Sessao NOT NULL, int,

    Data_Inicio NOT, NULL,VARCHAR (255),

    DataSystem_Inicio, NOT NULL,VARCHAR (255)

    Hora_Inicio, NOT, NULL, VARCHAR (255),

    HoraSystem_Inicio, NOT, NULL, VARCHAR (255),

    Id_Atividade, NOT, NULL, INT,

    Id_Projeto, NOT, NULL, INT,

    User_name, NOT, NULL, VARCHAR (255),

    Sub_atividade, NOT, NULL, VARCHAR (255),

    Status, NOT, NULL, VARCHAR (255),

    DataSystem_Fim, NOT NULL, VARCHAR (255),

    Data_Fim, NOT NULL, VARCHAR (255),

    Hora_Fim, NOT NULL, VARCHAR (255),

    HoraSystem_Fim, NOT NULL, VARCHAR (255));`