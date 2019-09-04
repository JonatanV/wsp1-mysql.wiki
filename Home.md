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

 

