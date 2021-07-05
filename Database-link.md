The final step for the server is to connect to the DOL database previously created.

## On Windows10

Go into the DOL release directory extracted in the previous step and launch the program "DOLConfig.exe" : 

[[/images/link-1.png]]

If you intend to have your client and server on the same machine for testing purpose, you can keep "IP Address" to "0.0.0.0". 

Else you will have to indicate the local IP address of your machine where the DOL server will run or the external IP address if you intend to give access to external users.

In the Database tab, you need to indicate the username "root" and his password to access your MariaDB database. You have also to select the "Database type" to "MySQL" : 

[[/images/link-2.png]]

Once done, validate your settings with the "Save configuration" button.

Your server is now ready to be launched !

## On Linux 

Go into the DOL release directory extracted in the previous step.

You can launch the program "DOLConfig.exe" but we need to have "mono" installed before : 

    sudo apt install -y mono-complete

ss 