The setup of admin or gamemaster account update can be done via SQL : 

## Define admin

    update Account set PrivLevel=3 where Name='accountname'

## Define gamemaster 

    update Account set PrivLevel=2 where Name='accountname'

