# Using Zone commands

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


