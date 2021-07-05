Now that the database is created, we need to fill it with content data. 
The public DB from Eve-of-Darkness github will be the golden source for that.

## On Windows 10

Go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

There's no release define for this repo, so you can download the latest image via the "code" button and "Download ZIP" :

[[/images/db-1.png]]

Extract this archive in a dedicated directory and go into the "public-db-master/src/scripts/config" folder.

Rename the file "config.template.xml" to "config.xml" : 

[[/images/db-2.png]]

Now go into "public-db-master/src/scripts/bin/windows" and launch the "concat.exe".

[[/images/db-3.png]]

Confirm all the warning messages : after a few seconds, the file "public-db.sql" should be created in this directory.

Open HeidiSQL and connect to your DOL database.

In the file menu, select "Execute an SQL file" and indicate the sql file "public-db-master/src/scripts/bin/windows/public-db.sql".

[[/images/db-4.png]]

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server.


## On Linux 

To populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

There's no release define for this repo, so you can download the latest image via the "code" button and "Download ZIP" :

[[/images/db-1.png]]

Extract this archive in a dedicated directory : 

    unzip db-public-master.zip
    cd db-public-master

Then go into the "src/scripts/config" folder : 

    cd src/scripts/config

Move the file as per below : 

    mv config.example.yml config.yml

Go into the "src/scripts/bin/linux" directory and launch "concat" : 

    cd ../bin/linux
    ./concat

A file named "public-db.sql" should be created in this folder after "concat" processing is completed.

Populate the "dol" database with this file : 

    mysql -u root -p -b dol < ./public-db.sql

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server :)



