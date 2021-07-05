The data storage for the DOL server requires a database : the one which will be created is via MariaDB.

## On Windows 10

The first step is to [download MariaDB Server](https://mariadb.org/download/) and to install the program : 

[[/images/mariadb-1.png]]

You need to define a password for the admin of the database server : 

[[/images/mariadb-2.png]]

Note this password carefully :)

Once the installation of the server is completed, you should have a new shortcut available for the HeidiSQL tool : 

[[/images/mariadb-3.png]]

This tool will be useful for the next steps.

Launch HeidiSQL in order to create a new database for DOL. 

Connect to your MariaDB server, via the user "root" and the password defined previously. Please note the type of network must be "MariaDB or MySQL" for this session : 

[[/images/mariadb-4.png]]

Once connected, clic on your curent session and right-clic to select the menu "Create a new > Database" : 

[[/images/mariadb-5.png]]

In the next screen, indicate the database name "dol" with the characterset "ut8_general_ci" and validate : 

[[/images/mariadb-6.png]]

That's it, your DOL database has been created !

## On Linux 
