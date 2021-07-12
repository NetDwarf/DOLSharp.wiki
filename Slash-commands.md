## Various GameMaster/Admin commands
<br>
<br><b>Command Player:</b>
<br>/player name <New Name>
<br>/player lastname <change/reset> <New lastname>
<br>/player level <New Level>
<br>/player realm <NewRealm
<br>/player inventory
<br>/player <rps/bps/xp/xpa/clxp> <amount>
<br>/player stat <stat type> <value>
<br>/player money <copp/silv/gold/plat/mith> <amount>
<br>/player respec <all/line/realm/dol/champion> <amount=1>
<br>/player model <reset/change> <modelid>
<br>/player friend <list/playerName>
<br>/player <rez/kill> <albs/mids/hibs/self/all>
<br>/player jump <group/guild/cg/bg> <name>
<br>/player kick <all>
<br>/player save <all>
<br>/player purge
<br>/player update
<br>/player info
<br>/player location - write a location string to the chat windows
<br>/player showgroup
<br>/player showeffects
<br>/player articredit <artifact>
<br>/player allchars <PlayerName>
<br>
<br><b>Command Debug :</b>
<br>/debug on &lt; then hit f12 to fly &gt; 
<br>/*j &lt; shows all jump loss &gt; 
<br>/*j &lt; name &gt; 
<br>
<br><b>Command Item :</b>
<br>/item blank - creates a blank item
<br>/item info <ItemTEmplateName> - get info on a Item Template
<br>/item create <ItemTemplateName> - [count] - create a new item from a template
<br>/item count <Amount> [slot #] - Change item count
<br>/item maxcount <Amount> [slot #] - Change max amount allowed in one slot
<br>/item packsize <Amount> [slot #] - change amount of items sold at once
<br>/item mode <ModelID> [slot #] - Change item model
<br>/item extension <ExtensionID> [slot #]- Change item Extension
<br>/item color <ColorID> [slot #] - Change item color
<br>/item effect <EffectID> [slot #] - change item effect
<br>/item name <NameID> [slot #] - change item name
<br>/item craftname <CrafterNameID> [slot #] - Change Item Crafter Name
<br>/item type <TypeID> [slot #] - change item type
<br>/item object <ObjectID> [slot #] - change object type
<br>/item hand <HandID> [slot #] - change item hand
<br>/item damagetype <DamageTypeID> [slot #] - change item damage type
<br>/item emblem <EmblemID> [slot #] - change item emblem
<br>/item price <platinum> <gold> <silver> <copper> [slot #] - change item price
<br>/item condition <con> <MaxCon> [slot #] - change the condition of an item
<br>/item quality <qua> [slot #] - change item quality
<br>/item durability <dur> <MaxDur> [slot #] - change an items durability
<br>/item ispickable <true/false> [slot #] - sets whether or not an item can be picked up
<br>/item isdropable <true/false> [slot #] - sets whether or not an item can be dropped
<br>/item istradeable <true/false> [slot #] -sets whether or not an item can be traded
<br>/item isstackable <true/false> [slot #] - sets whether or not an item can be stacked
<br>/item candropasloot <true/false> [slot #] - sets whether or not an item can be dropped as loot
<br>/item bonus <bonus> [slot #] - sets the item bonus
<br>/item mbonus <num> <BonusType> <value> [slot #] - Sets the item magical bonus (num 0= ExtraBonus)
<br>/item weight <weight> [slot #] - sets the item weight
<br>/item dps_af <NewDPS_AF> [slot #] - change item DPS_AF
<br>/item spd_abs <NEWSPD_ABS> [slot #] - change item SPD_ABS
<br>/item material <Material> <MaterialLevel> [slot #] - change item material
<br>/item scroll <ArtifactID> <PageNumber> - create an artfact scroll
<br>/item spell <Charges> <MaxCharges> <SpellID> [slot #] - change item spell charges #0
<br>/item spell1 <Charges> <MaxCharges> <SpellID> [slot #] - change item spell charges #1
<br>/item proc <SpellID> [slot #] - change item proc #0
<br>/item proc1 <SpellID> [slot #] - change item proc #1
<br>/item poison <Charges> <MaxCharges> <SpellID> [slot #] - Change Item Poison
<br>/item realm <num> [slot #] - Change item realm
<br>/item savetemplate <TemplateID> [slot #] - Create a new template
<br>/item templateid <TemplateID> [slot #] - change an items template ID
<br>/item findid <Part _of_id>
<br>/item findname <part_of_name>
<br>/item load <id_nb> Load an item from the DB and replace or add item to the ItemTemplate cache
<br>/item loadpackage <packageid> - load all items ina a package from the DB and replace or add to the itemTemplate cache
<br>/item bind <true/false> - does this item bind on equip?
<br>/item loadartifacts - reload all the artifact entries from the DB. ItemTemplates must be loaded separately and prior to loading artifacts
<br>
<br><b>Command Mob :</b>
<br>/mob create : Creates a Regular mob {Usually used for Signs}
<br>/mob model <ID> : Change the Model of the Mob
<br>/mob kill : Kills the Mob
<br>/mob remove : Removes The Mob From the DB
<br>/mob info : Shows The mobs Info
<br>/mob copy : Copies a Mob that you have Targeted
<br>/mob respawn <Number for Respawn> : I suggest you have it like 15000 {Sets Respawn Timer for the Mob}
<br>/mob movehere : Moves The Mob to Where you are standing
<br>/mob size <1-255> : Changes Mob Size
<br>/mob speed {Number} : Sets Mobs Speed
<br>/mob equiptemplate load <Id> : Loads the Equipment Template on The Mob
<br>/mob ghost : Makes the Mob Transperent
<br>/mob aggro <0...100%> : Sets the Aggro Range
<br>/mob name <Name> :Sets The Mobs Name
<br>/mob fly : Can move mob into Sky
<br>/mob fastcreate <ModelID> <Level> <number> [radius] [name] - to create multiple mobs within radius
<br>/mob nrandcreate <number> [radius] tp create multiple random mobs within radius
<br>/mob guild <name> - sets a mobs guild
<br>/mob range <distance> to set mobs aggro range
<br>/mob distance <maxdistiance> set mob max distance from its spawn (>0=real 0=no check > 0=individual
<br>/mob roaming <distance> - set mob random range radius (0=noroaming 1=standard > 0=individual
<br>/mob damagetype <eDamageType> set mob dmgtype
<br>/mob location say location information in the chat window
<br>/mob stealth makes mob stealthmode
<br>/mob statue toggles statue effect
<br>/mob noname still possible to target this mob but removes the name
<br>/mob heal restores mob to maximum
<br>/mob attack <playerName> makes mob attack the certain player
<br>/mob stat <statype> gives mob the stattype
<br>/mob stats shows mobs stats and resist
<br>/mob realm <eRealm> new mob realm
<br>/mob brain <ClassName> sets mob brain
<br>/mob questinfo shows mobs quest info
<br>/mob equipinfo shows mobs inventory info
<br>/mob hood toggle hood visability
<br>/mob gender <0=neutral 1= male 2=female>
<br>/mob path <PathID> associate the mob to specified path
<br>
<br><b>For a Custom script mob it would look like this :</b>
<br>/mob create DOL.GS.Trainer.warlockTrainer
<br>/mob create DOL.GS.Blacksmith
<br>/mob create DOL.GS.Scripts.ProcNPC1
<br>/mob create DOL.GS.GameBountyMerchant
<br>
<br>
<br><b>Command Npc:</b>
<br>/np/npc say <text> : Makes the NPC say what you wrote
<br>/npc yell <text> : Makes the NPC yell what you wrote
<br>/npc emote <emote Id> : Makes the NPC do an emote
<br>
<br><b>Command ban :</b>
<br>/ban ip <account or playername> <reason> Ban selected IP Address
<br>/ban account <playerName> <reason> Ban selected account
<br>/ban both <player.Name> <reason> Ban selected account and its related IP Address
<br>
<br><b>Command Cast :</b>
<br>/cast <effect/cast/spell/sound> <id> Cast the Spell/Visual/Effect/Sound associated with the ID
<br>
<br><b>Command Account :</b>
<br>/account create <AccountName> <password>
<br>/account changepassword <Accountname> <NewPassword>
<br>/account delete <AccountName>
<br>/account deletecharacter <CharacterName>
<br>/account movecharacter <CharacterName> <NewAccountName>
<br>/account status <AccountName> <Level>
<br>/account unban <AccountName>
<br>/account accountname <CharacterName>
<br>
<br><b>Command Mute :</b>
<br>/mute <PlayerName> mutes player from broadcast chat
<br>
<br><b>Command Object :</b>
<br>/object info - to get information about the object
<br>/object movehere - to move the object to your location
<br>/object create [ObjectClassName](If Needed) creates a new object/scripted one
<br>/object fastcreate [name] [modelid] to create the specified object
<br>/object model <newModel> to set the model to the NewModel
<br>/object emblem <newEmblem> to set the emblem to the newEmblem
<br>/object name <newName> to set the targeted object name to NewName
<br>/object noname - to remove the targeted object name
<br>/object remove to remove the targeted object
<br>/object save to save the object
<br>/object target - to target nearest object
<br>
<br><b>Command : Plvl</b>
<br>/plvl <newPlvl> [PlayerName]
<br>/plvl single <command> <PlayerName>
<br>/plvl singleaccount <command> [AccountName]
<br>/plvl remove <command> [PlayerName]
<br>
<br>plvl 1 : Is a Normal Player
<br>plvl 2 : Is a Gamemaster
<br>plvl 3 : Is an Admin
<br>
<br>
<br><b>Command GmRelic :</b>
<br>/gm relic <magic/strength> <realm>
<br>
<br><b>Command Jump :</b>
<br>/jump to <playerName>
<br>/jump to <#ClientID> - /jump to #10
<br>/jump to <Name <Realm ID>
<br>/jump to <x> <y> <z> [<RegionID>]
<br>/jump <PlayerName> to <x> <y> <z>
<br>/jump <PlayerName> to <x> <y> <z> [<RegionID>]
<br>/jump <Playername> to <PlayerName>
<br>/jump to GT
<br>/jump rel <x> <y> <z>
<br>/jump push - push currect location to the stack
<br>/jump pop - pop previous location & jump to it
<br>
<br><b>Command Keep :</b>
<br>/keep fastcreate <type> <id> <name> To create a Keep with base template
<br>/keep fastcreate to show all template availble in fast create
<br>/keep create <keepid> <baselevel> <radius (set 0 for default)> <Name< to create a keep
<br>/keep towercreate <keepid> <baselevel> <name> to create a tower
<br>/keep remove tp remove a keep
<br>/keep name <Name> to change the name
<br>/keep keepid <KeepID> to assign a keepid to keep
<br>/keep level <level> to change level of the keep
<br>/keep baselevel <level> to change the baselevel of the keep
<br>/keep save to save keeps into the DB
<br>/keep addteleporter to create a teleporter stone
<br>/keep addbanner <realm/guild> to create a banner
<br>/keep realm <newRealm> to change the realm of the keep
<br>/keep radius <NewRadius(0 is default)> to change the radius of a keep
<br>
<br>The Command /harm :
<br>/harm <Number> : harms the player or mob for the ammount
<br>
<br>The Command /heal :
<br>/heal : Heals the Player or Mob to Full
<br>
<br>/cmd is a big help
<br>
<br>Additions from baradien 
<br>
<br>/addbind - add a bindpoint to that location
<br>
<br>addhookpoint command
<br>/addhookpoint add <skin> <id> to add an hookpoint
<br>
<br>announce command
<br>/announce <send|window|center|confirm|log> <message>
<br>area command
<br>/area create <name> <type(circle|square)> <radius> <broadcast(y|n)> <soundid>
<br>
<br>kick command
<br>/kick <playername> To kick the player
<br>/kick <#clientID> ex. /kick #10
<br>
<br>clientlist command
<br>/clientlist - give all the clients who plays in-game (this is in character menu included)
<br>
<br>crafting command
<br>/crafting add <craftskillID> <startlevel> to add a new crafting skill to your target
<br>/crafting change <craftingskillID> <amount> to increase or decrease the crafting skill level of your target
<br>/crafting id - To have the list of all crafting skills with their id
<br>
<br><b>faction command</b>
<br>/faction create <name> <base aggro level> to create a faction
<br>/faction assign - to assign the faction to the target mob
<br>/faction addfriend <factionid> - to add faction friend to the current faction
<br>/faction addenemy <factionid> - to add faction enemy to the current faction
<br>/faction list - to have a list of all faction
<br>/faction select <factionid> - to select the faction with this id
<br>
<br><b>gmappeal command</b>
<br>/gmappeal view <playername> - views the appeal of a specific player
<br>/gmappeal list - lists of all appeals from online players only, in a window
<br>/gmappeal listall - lists of all appeals from online/offline players , in a window
<br>/gmappeal assist <player name> - take ownership of the player's appeal and lets other staff know that you are helping this player
<br>/gmappeal jumpto - will jump you to the player you are currently assisting (most use /gmappeal assist first)
<br>/gmappeal jumpback - will jump you back to where you were after you've helped the player (most use /gmappeal jumpto first)
<br>/gmappeal close <player name> - closes the appeal and removes it from the queue
<br>
<br>
<br>/gmhelp
<br>/instance
<br>/kick or /k
<br>/keepguard
<br>/language change your server language
<br>/merchant
<br>/minorelic
<br>/morph change there model of player for period of time (10 min)
<br>/mountgm - mount a steed
<br>/ngg - npc Gear Generator
<br>/npcdebug - writes information of all npcs in a region to the console
<br>/path
<br>/siegeweapon
<br>/speed
<br>/te or /team send to all gm's and admin's
<br>/titlegm
<br>/viewreports
<br>/weather