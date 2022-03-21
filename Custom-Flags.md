# Custom Flags

A custom flag can be used to gain more control over a zone. You can use cusotm flags to link plugins to zones so its a useful tool for users, admins and developers. 

Sadly custom flags can only be developed by a developer, no config file you can edit to create one sadly, but if you are a developer, then heres a tutorial that only assumes you know basic Java and Sponge. 

## Developing a custom flag

When it comes to custom flags, there are two main types (Standard and Tagged). These differ in implementation with Tagged being the easiest to implement, yet the most limiting.

All flags (custom and regular) come in two parts, the first being the FlagType which is a fixed object where only one is known at any given time -if your aware of a enum or Sponge Key then you should be familier with the concept-. The other is the flag itself which is then stored onto the Zone. There is also the listener for the flag, which while not part of the flag itself, is part of the requirements for getting the flag to do something

### Tagged Flag

The Tagged flag is a flag whereby its only ability is to be either enabled or disabled. It cannot store any more information when it comes to saving and loading the flag. 

By its nature, the tagged flag is very simple to implement, so for this example, we will be making the implementation for the Door interaction. First lets create the flag class. 

```java
import org.jetbrains.annotations.NotNull;
import org.zone.region.flag.Flag;
import org.zone.region.flag.FlagTypes;
import org.zone.region.group.key.GroupKey;
import org.zone.region.group.key.GroupKeys;

public class DoorInteractionFlag implements Flag.TaggedFlag, Flag.AffectsPlayer {

}
```

Here you can see I have implemented both ``TaggedFlag`` and ``AffectsPlayer``. The Affects player gives the flag a permission node in which if the player attempting to interact with the flag doesn't have, then the result will not take effect, this is also used when the zone is at war whereby noone has the permission node, allowing enemies to fight a fair battle. 

Next we will leave the implementation for now and move onto the flag type. With the flag type we once again need to state that it is a tagged flag, however we don't need to specify anything else. 

```java
import org.jetbrains.annotations.NotNull;
import org.spongepowered.plugin.PluginContainer;
import org.zone.ZonePlugin;
import org.zone.region.flag.FlagType;

public class DoorInteractionFlagType implements FlagType.TaggedFlagType<DoorInteractionFlag> {

}
```

Note how in the generics of the ``TaggedFlagType`` we need to specify a flag class, this would be the flag class that we previously created. After that lets implement the type

```java
import org.jetbrains.annotations.NotNull;
import org.spongepowered.plugin.PluginContainer;
import org.zone.ZonePlugin;
import org.zone.region.flag.FlagType;

public class DoorInteractionFlagType implements FlagType.TaggedFlagType<DoorInteractionFlag> {

    public static final String NAME = "Door Interaction";
    public static final String KEY = "interact_door";

    @Override
    public @NotNull String getName() {
        return NAME;
    }

    @Override
    public @NotNull PluginContainer getPlugin() {
        return ZonePlugin.getZonesPlugin().getPluginContainer();
    }

    @Override
    public @NotNull String getKey() {
        return KEY;
    }
}
```

First of all we have the ID details such as that of your plugin and the key (id name) of the flag type. The name of the flag is the one used to display to the user if needed. 

After that a Tagged flagtype needs a way of creating a flag object from it, so lets implement that. 

```java
    @Override
    public DoorInteractionFlag createCopyOfDefault() {
        return new DoorInteractionFlag();
    }
```

Then we store this flag type somewhere in memory - A FlagTypes class of your own - which then ensures that only one flagtype of this class is active. 

Then back in the Flag class, we implement the methods

```java
import org.jetbrains.annotations.NotNull;
import org.zone.region.flag.Flag;
import org.zone.region.flag.FlagTypes;
import org.zone.region.group.key.GroupKey;
import org.zone.region.group.key.GroupKeys;

public class DoorInteractionFlag implements Flag.TaggedFlag, Flag.AffectsPlayer {

    @Override
    public @NotNull DoorInteractionFlagType getType() {
        return FlagTypes.DOOR_INTERACTION;
    }

    @Override
    public @NotNull GroupKey getRequiredKey() {
        return GroupKeys.INTERACT_DOOR;
    }
}
```

The ``Groupkeys`` implementation is much like the FlagType implementation only easier as you don't have a regular class attached too. 

The next stage would be registring the FlagType

```java
    @Listener
    public void onServerStarting(final StartingEngineEvent<Server> event) {
        ZonePlugin.getPlugin().getFlagManager().register(FlagTypes.DOOR_INTERACTION);
    }
```

Note how the event used is ``StartingEngineEvent``, it doesn't need to be this event, however it does need to occur before the zones are loaded (which is ``StartedEngineEvent`` however after ``Zones-Protect`` has been constructed. 

If you have a `Dev-Mode` enabled version of ``Zones-Protect`` you may wish to check that the flag is being registered by compiling your plugin, launching the server with both ``Zones-Project`` and your plugin then once the server has booted, run the command ``zones dev flags`` and check if your flag type is showing 


## Standard flag

When it comes to more advanced flags, you typically need more data to be held in the zone. This is where standard flags come in as your able to hold all the data you like, however they are more difficult to implement (not by a lot though). 

Much like Tagged flag, there are only two required classes, the flagtype and flag, however this time they come with more methods to implement. 

Lets once again have a example, in this case a greeting message. First of all we shall start of with the regular flag class. 

```java
import net.kyori.adventure.text.Component;
import org.jetbrains.annotations.NotNull;
import org.zone.region.flag.Flag;

public class GreetingsFlag implements Flag.Serializable {

    private @NotNull Component text;

    public GreetingsFlag(@NotNull Component greetingsMessage) {
        this.text = greetingsMessage;
    }

}

```

Note how I implemented ``Flag.Serializable`` which may hint at why this type of flag can hold all the data you wish. 

After that im going to create the flag type. 

```java
package org.zone.region.flag.entity.player.move.greetings;

import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.serializer.gson.GsonComponentSerializer;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;
import org.spongepowered.configurate.ConfigurationNode;
import org.spongepowered.plugin.PluginContainer;
import org.zone.Serializable;
import org.zone.ZonePlugin;
import org.zone.region.flag.FlagType;
import org.zone.region.flag.entity.player.display.MessageDisplay;
import org.zone.region.flag.entity.player.display.MessageDisplayType;
import org.zone.region.flag.entity.player.display.MessageDisplayTypes;

import java.io.IOException;
import java.util.Optional;

public class GreetingsFlagType implements FlagType.SerializableType<GreetingsFlag> {

    @Override
    public @NotNull String getName() {
        return "Greetings";
    }

    @Override
    public @NotNull PluginContainer getPlugin() {
        return ZonePlugin.getZonesPlugin().getPluginContainer();
    }

    @Override
    public @NotNull String getKey() {
        return "greetings";
    }

    @Override
    public @NotNull Optional<GreetingsFlag> createCopyOfDefaultFlag() {
        return Optional.empty();
    }

}
```

Once again note the implementation. To save myself repeating, I have already implemented the methods for the flag id. 

We then have the method of ``createCopyOfDefaultFlag`` which returns a ``Optional.empty()``. If it were to return a flag, then the admin of the server would have access to it on the defaults allowing them to change the properties of the flag on a newly created zone. It can however return empty for flags that do not make sense to be on by default such as a greetings message. 

After that we then get into the two other methods 

```java
    @Override
    public void save(@NotNull ConfigurationNode node, @Nullable GreetingsFlag save) throws
            IOException {
    }
```

Note how save can accept ``null`` as a flag, this acts as a way to clear all the properties of the flag from the file for a quick delete. 

The save is for saving the properties that is required to load. The node given to you is a unquie place in the file specificly for your flag, so don't worry about stepping on another flags nodes  

```java
    @Override
    public void save(@NotNull ConfigurationNode node, @Nullable GreetingsFlag save) throws
            IOException {
        if (save == null) {
            node.node("Message").set(null);
            return;
        }
        Component message = save.getGreetingsMessage();
        String componentAsString = GsonComponentSerializer.gson().serialize(message);
        node.node("Message").set(componentAsString);
    }
```

After that we do the whole thing in reverse to then load the flag up 

```java
    @Override
    public @NotNull GreetingsFlag load(@NotNull ConfigurationNode node) throws IOException {
        String message = node.node("Message").getString();
        if (message == null) {
            throw new IOException("Could not get message");
        }
        Component component = GsonComponentSerializer.gson().deserialize(message);
        return new GreetingsFlag(component);
    }
```

The load expects to fully load a flag, however if there is a issue, then simply throw a IOException 

And thats it, register the flag the same way as you would with a Taggable, add a listener and your all good to go

## Flags listener



Once all that is over and done with, its time to implement your flag's listener, as this is different based upon what your flag, we won't be giving the full example, however if you wish to see the door interaction flag listener you can find it [Here](https://github.com/Zone-Protect/Zone-protect/blob/master/src/main/java/org/zone/region/flag/entity/player/interact/door/DoorInteractListener.java).

Instead, here is some useful tips on implementing your listener:

### Get flag from zone

```java
Zone zone;
Optional<DoorInteractionFlag> opFlag = zone.getFlag(FlagTypes.DOOR_INTERACTION);
```

Note it returns a optional of your flag, if your flag is not part of the zone, it will return ``Optional.empty()``. By default all flags are not included with any zone, however a admin can include some flags to be on a zone by default. If you wish to add a flag by default, it is recommended to listen to the zone created post event and adding your flag there, but keep in mind that this will not include any zones that have been created before your plugin and/or any zones that have had your flag removed. 

### 



