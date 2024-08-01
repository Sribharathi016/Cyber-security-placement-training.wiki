# Day 11
## SQL table creation in mysql workbench

STEP 1: Open the MySQL workbench and create a connection.

STEP 2: Create a database by a name. eg: create database students;

STEP 3: Using the command show we can see the created database. eg: show databases;

STEP 4:Using the created database we are going to create the table in the database. so we are using the command use. eg: use students;

STEP 5: Create the table name, into the table we are going to insert the data such as id, email, bio, and country. eg: create table biodata( id int primary key auto_increment, email varchar(255) not null unique, bio text, country varchar(255) );

mention the primary id in the id in which the id should be in the form of unique value. email and country as varchar in which variable and character and should be in the 255 letters.

STEP 6: insert the values such as id, email, bio and country into the table. eg:insert into biodata (email,bio,country) values( '[sribharathibcy@rathinam.in](mailto:sribharathicy@rathinam.in)', 'bsc cs with cy', 'cbe' );

STEP 7:select the table to view the table. eg: select * from biodata;

STEP 8: To add more students in the table use the command insert. eg: insert into biodata (email,bio,country) values....

STEP 9: To select the id and email only use - select id,email from biodata;

STEP 10: To select the 2 student detail in the table. eg: select email,id from biodata limit 2;

STEP 11: To select the students in ascending order in the table. eg: select id,email from biodata order by id asc;

STEP 12:To select the students in descending order in the table. eg: select id,email from biodata order by id desc;

STEP 13: To select the specific place use: eg:select id,email from biodata where country='Tamilnadu, cbe';

STEP 14: TO select email and id where id >1 and <=1. eg: select id,email from biodata where id>1;
select id,email from biodata where id<=1;





