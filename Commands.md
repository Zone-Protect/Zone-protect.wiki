# Using Zone commands

## Create a zone

Creating a zone can be done in two ways. By chunk or by exact. This means if you want the fine controls of being exact then you can but if you just want to quickly put up your borders then you can also. If you are a admin of a server and wish zones to be within chunks then this is also possible too by preventing anyone from having the create by exact command permission. 

The command for both exact and chunk work in the same way. Simply run the ``start`` command, walk the bounds of your new zone, then run the ``end`` command. 

The start command takes the name of the zone, this is used for saving purposes mainly, however you may see the zone name popup in places

``/zone create bounds end``

``/zone create bounds exact <name of zone>``

``/zone create bounds chunk <name of zone>``

### Sub zones

Sub zones work in the same way as regular zones, however the command to start them only works if you are standing within the zone itself. You run the same ``end`` command

``/zone create sub bounds exact <name of zone>``

``/zone create sub bounds exact <name of zone>``

## Plugin info

The plugin info command is a great tools for when you need assistance and the person helping you asks for the version number (We hate it when you say "latest" as there are betas, full releases, alphas, etc and 3/10 the "latest" isnt actually the latest in its category, so we prefer version numbers 

``/zone info``

This command will give you more then the version infomation, but also state other details that proove useful when asking for help such as if the plugin is a offical build or is a different plugin using the same codebase (also known as forks)

## Zone info
 TODO

## Leave zone

If you wish to leave a zone then its a simple command. Nothing special about it its just makes you leave the zone. 

``/zone leave <zone id>``


## Member control

When it comes to your zone, you want to get the groups right and place your members within the correct group. By default there are three groups (Visitor, Home owner and Owner), however this can be changed to suit your needs. The only group that cannot be removed is the Visitor group as this is the group that everyone is by default, all other groups can be changed, removed or added to suit your needs. 

### Adding/changing a members group

If you wish to add a new member or change a current members group (even to visitor) then run the following command

``/zone region member <zoneid> change <player name> <group id>``

### Removing a player from the group

Please read adding/changing a members group

``/zone region member <zoneid> change <player name> zones:visior``

## other
TODO


# Developing Commands

## Command System

Zones doesn't use the Sponge command system as while it is amazing, it couldn't offer the exact control needed without over complicating the way Zones uses it. Thankfully there was already a command system that suited the need already cooked up called the ``Translate Core Command System`` and while it was designed for ``Translate Core`` plugins, it could be modified slightly to target Sponge. 

With that being said, I would highly recommend reading its [Bukkit port's Wiki](https://github.com/mosemister/BukkitCommandSystem/wiki) on how the command system works as it will give you a much more clear idea of the inner workings. That being said there are some changes done to it to suit the need of Sponge and Zones. 

### Sponge changes

The first one is that the ``BukkitCommandWrapper`` is now [ZoneSpongeCommand](https://github.com/mosemister/Zone-protect/blob/master/src/main/java/org/zone/commands/structure/ZoneSpongeCommand.java) which can now accept commands into it on the go, so if you wish to register a sub command into the ``/Zone`` command, you can. 

Another change is argument suggestions now return ``CommandCompletion`` instead of ``String`` as this giives more control to Sponge. 

### More Arguments

When it comes to arguments to help develop commands, Zone-Protect comes with a few arguments not found in the original Wiki

#### Zone Argument

The zone argument will provide a Zone, you as the developer get to control which zones are shown using the ``ZoneArgumentPropertiesBuilder`` 

```java
ZoneArgument argument = new ZoneArgument("id", new ZoneArgument.ZoneArgumentPropertiesBuilder());
```

The properties builder has a few options including limiting it to only true zones, limiting it to zones that have a specific ``GroupKey``, etc and each of these filters can be ignored if the user has a specific permission for those who want to hide the command to owners of the zone or the admins of the server. 

#### Zone Group Argument

If you need access to a group within a zone, this is your command. 

This argument requires a ``ZoneArgument`` to be used in the command before this argument comes up to be able to grab the groups from that zone

```java
ZoneArgument argument;
ZoneGroupArgument groupArgument = new ZoneGroupArgument("Id", argument);
```


