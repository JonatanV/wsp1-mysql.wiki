# Kommandon

# Git
* clone URL 
* commit -m "msg"
* push
* pull
* add FILNAMN 

# PHP
Kör de här i etc/apache2/
* sudo a2enmod userdir
* sudo service apache2 rastart 

Flytta till /mods/available
kör sudo nano php7.2.conf



* surfa in på localhost
* localhost/~ANVÄNDARNAMN
* från terminalen gå in till /public_html
* gör en fil vid namn info.php
* skriv i filen <?php phpinfo();?>  

# mySQL

* Datbas
    tables
        columns
            rows
för att göra en ny databas 

    create database namn;

## skapar ett table


    create table 'namn'(id int unsigned auto_increment, primary key (id)) engine=innodb;


 ## skapar en ändring i table


    alter table test add body varchar(255) not null;


## Visar table test

    describe 'namn'

    +-------+------------------+------+-----+---------+----------------+
    | Field | Type             | Null | Key | Default | Extra          |
    +-------+------------------+------+-----+---------+----------------+
    | id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | body  | varchar(255)     | NO   |     | NULL    |                |
    +-------+------------------+------+-----+---------+----------------+

## LÄgger till en rad i table
    
    insert into test (body) values ("Hello");

## Visar det som finns i table 
    
    describe 'test';

## sätter in något i tablet
    
    insert into test (body) values ("Hello");

## klop

    +------------+------------------+------+-----+---------+----------------+
    | Field      | Type             | Null | Key | Default | Extra          |
    +------------+------------------+------+-----+---------+----------------+
    | id         | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | body       | varchar(140)     | NO   |     | NULL    |                |
    | created_at | timestamp        | YES  |     | NULL    |                |
    | updated_at | timestamp        | YES  |     | NULL    |                |
    +------------+------------------+------+-----+---------+----------------+

## skapar ett table som heter tweet och i tweet finns det två kolumner
   
    create table tweet(id int unsigned auto_increment, body varchar(140)not null, primary key(id)) engine=innodb;
 
## Ändrar i ett table och lägger till två kolumner 
   
    alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;

OBS när man ska göra flera klmuner på en gång så kan man dela upp det man lägger till någre i create kommandot och sedan alter och lägger till fler så att det blir lättare att felsöka om det blir fel    
    
## För att ändra i ett inlägg

     update 'table' set body = "we meet again" where id = 'vilken rad som ska ändras';


 

