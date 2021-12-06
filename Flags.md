# Built in Flags

Flags are datapoints within the zones plugin designed to modify your zone in one way or another. Some you may find useful, some not. All flags can be used as default with the customisations you wish.

If there is a flag you wish or a flag you wish to be modified, then please post on our issues page. You maybe surprised at how much we add with open arms.  

## Player

### Greetings

When a player enters a new zone, the greetings flag will kick in sending the player a specified message.

### Player prevention

When a player walks into the zone, they will automatically return to the previous position (this includes teleporting in). 

## Door interaction

When activate, a player without the correctly privileges will not be able to interact with doors. This means they are unable to open or close them. 

## Block Break Prevention

This flag prevents players who dont have the correct privilege from breaking blocks.

## Monster

### Monster Prevention

The monster prevention flag is designed to prevent monsters from entering your zone. 

This flag can only be enabled or disabled so far. 





# Developing with flags

Flags are one of the bread and butters of any zone based protection plugin, so it makes sense to learn how to manipulate them to your needs. 

We go over creating custom flags in [this tutorial](https://github.com/mosemister/Zone-protect/wiki/Custom-Flags) however it makes sense to know how to control flags before you attempt to make one. 

All flags are split into three classes. The Flag, The FlagType and the FlagListener. In this tutorial we will only focus on the first two from that list as manipulation over the listener just isn't something that should happen. 

## Developing with Flag Types

If you need access to one of the flag types found within the Zone-Project are found in the [FlagTypes](https://github.com/mosemister/Zone-protect/blob/master/src/main/java/org/zone/region/flag/FlagTypes.java) class, however if your needing all known FlagTypes (custom and none alike) then use the following

``` java
Collection<FlagType<?>> flagTypes = ZonePlugin.getFlagManager().getRegistered();
```

Each of these flags will have a unquie ID. 

