# Built in Flags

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

