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

You can launch the program "DOLConfig.exe" but you need before to have "mono" installed : 

    sudo apt install -y mono-complete

Now launch the configuration tool : 

    LANG=en_US.CP1252 mono --debug --gc=sgen --server DOLConfig.exe

As there's no config directory, the below message is displayed : 

[[/images/linux-link-1.png]]

Confirm the message to go to next step : 

[[/images/linux-link-2.png]]

If you intend to have your client and server on the same machine for testing purpose, you can keep "IP Address" to "0.0.0.0". 

Else you will have to indicate the local IP address of your machine where the DOL server will run or the external IP address if you intend to give access to external users.

In the Database tab, you need to indicate the username "root" and his password to access your MariaDB database. You have also to select the "Database type" to "MySQL" : 

[[/images/linux-link-3.png]]

Once done, validate your settings with the "Save configuration" button and close the program.

Your server is now ready to be launched !

Below is for informative purpose the "serverconfig.xml" file generated in the "config" directory : 

    <?xml version="1.0" standalone="yes"?>
    <root>
      <Server>
        <Port>10300</Port>
        <IP>192.168.1.42</IP>
        <RegionIP>0.0.0.0</RegionIP>
        <RegionPort>10400</RegionPort>
        <UdpIP>0.0.0.0</UdpIP>
        <UdpPort>10400</UdpPort>
        <EnableUPnP>True</EnableUPnP>
        <DetectRegionIP>True</DetectRegionIP>
        <ServerName>Dawn Of Light</ServerName>
        <ServerNameShort>DOLSERVER</ServerNameShort>
        <LogConfigFile>./config/logconfig.xml</LogConfigFile>
        <ScriptCompilationTarget>./lib/GameServerScripts.dll</ScriptCompilationTarget>
        <ScriptAssemblies>System.dll,System.Xml.dll</ScriptAssemblies>
        <EnableCompilation>True</EnableCompilation>
        <AutoAccountCreation>True</AutoAccountCreation>
        <GameType>Normal</GameType>
        <CheatLoggerName>cheats</CheatLoggerName>
        <GMActionLoggerName>gmactions</GMActionLoggerName>
        <InvalidNamesFile>./config/invalidnames.txt</InvalidNamesFile>
        <DBType>MYSQL</DBType>
        <DBConnectionString>server=localhost;port=3306;database=dol;user id=root;password=mypass;treattinyasboolean=False</DBConnectionString>
        <DBAutosave>True</DBAutosave>
        <DBAutosaveInterval>10</DBAutosaveInterval>
        <CpuUse>4</CpuUse>
        <ZoneConfigFile />
        <RegionConfigFile />
      </Server>
    </root>
    