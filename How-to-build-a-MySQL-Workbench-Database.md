# How to build a MySQL Workbench Database

## Creating the connexion

1. Step 1: Open MySQL Workbench

2. Step 2: Click New Connection towards the bottom left of MySQL Workbench. 

![](https://imh01-inmotionhosting1.netdna-ssl.com/support/images/stories/website/databases/connect-database-mysql-workbench/mysql-workbench-1-new-connection.gif)

3. Step 3: Type your Database connection credentials.

![](https://imh01-inmotionhosting1.netdna-ssl.com/support/images/stories/website/databases/connect-database-mysql-workbench/mysql-workbench-2-connection-setting.gif)

Connection Name: You can name this whatever you like.

Connection Method: Standard (TCP/IP).

Hostname: You can use your domain our your cPanel IP address.

Port: 3306

Username: Your cPanel username or the user you created for the database.

Password: cPanel password or the password for the database user that was created.

Default Schema: This can be left blank.

Click Test Connection. 

4. Enter your password.

![](https://imh01-inmotionhosting1.netdna-ssl.com/support/images/stories/website/databases/connect-database-mysql-workbench/mysql-workbench-3-password.gif)

       Don't forget to save the password in vault

5. Validate the connexion settings

![](https://imh01-inmotionhosting1.netdna-ssl.com/support/images/stories/website/databases/connect-database-mysql-workbench/mysql-workbench-5-click-ok.gif)

6. Your connexion should be successful

![](https://imh01-inmotionhosting1.netdna-ssl.com/support/images/stories/website/databases/connect-database-mysql-workbench/mysql-workbench-6-open-connection.gif)

It is now time to create the database. 


***


## Creating a model

1. On the home screen, click the models view from the sidebar and then click (+) next to **Models**. Alternatively, you can click **File** and then **New Model** from the menu (shown in the figure that follows).

![](https://dev.mysql.com/doc/workbench/en/images/wb-getting-started-tutorial-model-myfirstconnection-home.png)

A model can contain multiple schemas. Note that when you create a new model, it contains the _mydb schema_ by default. You can change the name of this default schema as needed or you can delete it.

2. Click the **(+)** button on the right side of the Physical Schemas toolbar to add a new schema. The default schema name is new_schema1, which you can now change to _iot_ by modifying its **Name field**. Confirm this change in the Physical Schemas panel shown in the next figure. Now you are ready to add a table.

![](https://dev.mysql.com/doc/workbench/en/images/wb-getting-started-tutorial-new-schema.png)

3. Double-click **Add Table** in the Physical Schemas section.

4. This automatically loads the table editor with the default table name _table1_. Edit the **Table Name** field to change the table name from _table1_ to _acquisition_.

5. Next, add columns to your table. Double-click a **Column Name** cell and the first field defaults to _acquisitionid_ because (by default) MySQL Workbench appends id to the table name for the initial field. Change _acquisitionid_ to _acquisition_id_ and keep the Datatype as INT, and also select the PK (PRIMARY KEY), NN (NOT NULL), and AI (AUTO_INCREMENT) check boxes.

6. Add additional columns as you need them. 

7. Save the model by choosing File and then Save Model from the menu, or click the **Save Model to Current File** icon on the menu toolbar. 


***

## Forward database (link it to the connexion IP)

1. Select **Database** and then **Forward Engineer** from the menu to open the Forward Engineer to Database wizard.

2. The Connection Options step selects the MySQL connection and optionally sets additional options for the selected MySQL connection. Make any necessary connection changes and then click Next.

3. The Options step lists optional advanced options. You can ignore these options and click Next. 

4. Select an object to export to the live MySQL server. In this case, there is only table(s). Select the **Export MySQL Table Objects** check box (as the figure that shows) and then click Next.

![](https://dev.mysql.com/doc/workbench/en/images/wb-getting-started-tutorial-model-select-objects.png)

5. Click Next to execute the forward-engineering process. You can review the script to make sure that you understand the operations that will be carried out.

![](https://dev.mysql.com/doc/workbench/en/images/wb-getting-started-tutorial-review-sql-script.png)

6. The Commit Progress step confirms that each task was executed. Click Show Logs to view the logs. If no errors are present, click Close to close the wizard.

7. The new _iot_ database is now present on the MySQL server. Confirm this by opening the MySQL connection and viewing the schema list, or by executing SHOW DATABASES from the MySQL Command Line Client (mysql).

8. Click the Save Model to Current File icon on the menu toolbar to save the model.








This tutorial was completed thanks to the already existing documentation:

1. [inmotionhosting.com](1.	https://www.inmotionhosting.com/support/website/database-connections/connect-database-remotely-mysql-workbench)

2. [dev.mysql.com](https://dev.mysql.com/doc/workbench/en/wb-getting-started-tutorial-creating-a-model.html)

