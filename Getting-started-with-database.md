# Step 1: Install EasyPHP

In order to create our database, we choose to use EasyPHP.


![](http://www.easyphp.org/libraries/img/logo_easyphp-devserver_38x38.png)

So firstly we need to install it and then setup the server with the database.
You can download EasyPHP here: http://www.easyphp.org/download.php
You click on the installer you have just downloaded and run EasyPHP. 
When you have done that, do not panic if you don’t see any window opening. It is normal, you need to open the dashboard for that.

![](http://codingpearls.com/wp-content/uploads/2016/01/easyphp_09.png)

After that you can start the server, the database and open PhpMyAdmin.

![](https://www.nicolas-mauhin.fr/wp-content/uploads/2016/08/premiers-pas-easyphp-zone-serveurs-nicolas-mauhin.jpg)

# Step 2: Setup your database with PhpPMyAdmin

Firstly, you need to create the database.

![](https://zupimages.net/up/18/02/92in.png)

Then, you can add tables that are needed in your database, here we created our main table that is called room and is composed of two columns.

![](https://zupimages.net/up/18/02/i26n.png)

In this table, our two columns are ID_Room that will act as our primary key in this table (and as our secondary key in other tables) and Room_Name.
We set the name of the column, datatype, maximum size, attribute and so on …

![](https://zupimages.net/up/18/02/shk5.png)

After that we can create other tables in the same way.
In our case we create three more tables (sensor, previsionnal temperature, linear regression). 
And we wanted to be able to link data from those tables with the room table, for this we used this command SQL:

ALTER TABLE sensor
* ADD CONSTRAINT ID_Room
* FOREIGN KEY (ID_Room)
* REFERENCES room(ID_Room);

That allows us to set a given column to be a secondary (foreign) key in a given table with another column from another table as reference.

![](https://zupimages.net/up/18/02/6g5t.png)

As we can see here, ID_Room as been set as a secondary key.

Those are the basics to create the shell of your database, after you just need to fill it.
Don’t forget to link your database to your web application!

![](https://zupimages.net/up/18/02/8oxp.png)

