# Custom Flags

A custom flag can be used to gain more control over a zone. You can use cusotm flags to link plugins to zones so its a useful tool for users, admins and developers. 

Sadly custom flags can only be developed by a developer, no config file you can edit to create one sadly, but if you are a developer, then heres a tutorial that only assumes you know basic Java and Sponge. 

## Developing a custom flag

A custom flag requires three classes, the FlagType, the Flag and the Listener. The Listener can be combined between all your custom flags. So lets start with the Flag itself. 

In this example we will create a custom flag that sends a message to a player when that player enters the zone with a flag. 

### Flag

The flag class is the class used for the flag itself found stored in the Zone. 

The first thing that is required is you need to implement `Flag`. There are helper flags in the Flag class to assit with common issues such as ``Flag.Enabled`` for a flag which can be enabled and disabled as well as ``Flag.GroupKey`` which is a Flag where a specific group can bypass it. We will start of simple with just ``Flag``

```java
import org.jetbrains.annotations.NotNull;
import org.zone.region.flag.Flag;
import org.zone.region.flag.FlagType;

public class GreetingsFlag implements Flag {
    @Override
    public @NotNull FlagType<?> getType() {
        return null;
    }
}
```

We will ignore the ``getType`` for the time being as it relates to a class that is yet to be created. We are instead going to add the extra data for the flag to hold. In this case its just going to be the greeting message, for this we will use ``Component`` which is a text with colours. 

```java

public class GreetingsFlag implements Flag {

    private @Nullable Component text;
```

We will also add some constructors to make it easier to work with

```java
public class GreetingsFlag implements Flag {

    private @Nullable Component text;

    public GreetingsFlag(){
        this(null);
    }

    public GreetingsFlag(@Nullable Component text){
        this.text = text;
    }
```

After that, getters and setters

```java

    public Optional<Component> getMessage(){
        return Optional.ofNullable(this.text)
    }

    public void setMessage(@Nullable Componenet text){
        this.text = text;
    }

```

The end result should be as follows

```java
import net.kyori.adventure.text.Component;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;
import org.zone.region.flag.Flag;
import org.zone.region.flag.FlagType;

import java.util.Optional;

public class GreetingsFlag implements Flag {
    
    private @Nullable Component text;
    
    public GreetingsFlag(){
        this(null);
    }
    
    public GreetingsFlag(@Nullable Component component){
        this.text = component;
    }
    
    public Optional<Component> getMessage(){
        return Optional.ofNullable(this.text);
    }
    
    public void setMessage(@Nullable Component component){
        this.text = component;
    }
    
    @Override
    public @NotNull FlagType<?> getType() {
        return null;
    }
}

```

### FlagType

The flagtype class is the class used to state the type of flag, this is for the loading and saving the flag. 

The first thing to do is implement ``FlagType``, FlagType takes a generic of a flag, this should be the Flag the type is related to. 

You will want to store all flag types in a constant. Within ``Zone-Protect`` these are stored in ``FlagTypes`` however plugins hooking into zones may want to store these in there own ``FlagTypes`` class.

```java
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;
import org.spongepowered.configurate.ConfigurationNode;
import org.spongepowered.plugin.PluginContainer;
import org.zone.region.Zone;
import org.zone.region.flag.FlagType;

import java.io.IOException;
import java.util.Optional;

public class GreetingsFlagType implements FlagType<GreetingsFlag> {
    @Override
    public @NotNull String getName() {
        return null;
    }

    @Override
    public @NotNull PluginContainer getPlugin() {
        return null;
    }

    @Override
    public @NotNull String getKey() {
        return null;
    }

    @Override
    public @NotNull GreetingsFlag load(@NotNull ConfigurationNode node) throws IOException {
        return null;
    }

    @Override
    public void save(@NotNull ConfigurationNode node, @Nullable GreetingsFlag save) throws IOException {

    }

    @Override
    public boolean canApply(Zone zone) {
        return false;
    }

    @Override
    public Optional<GreetingsFlag> createCopyOfDefaultFlag() {
        return Optional.empty();
    }
}
```

Lets break this down. 

```java
    @Override
    public @NotNull String getName() {
        return "Greetings";
    }
```

The name is the display name of the flag, this is shown in text about the flag, typically found in command info. 


```java
    @Override
    public @NotNull PluginContainer getPlugin() {
        return YourPlugin.getPlugin().getContainer();
    }
```

This is the PluginContainer relating to your plugin, its required to determine the ID of the flag as well as the loading of the flag. This should return YOUR PLUGIN. 

```java
    @Override
    public @NotNull String getKey() {
        return "greetings";
    }

```

This is the key name of the flag, its the name given for when being used in a command argument and therefore should follow some rules. The first one is that it shouldn't have any spaces and the other one is no caps. use ``_`` instead of spaces and all lowercase letters. 

```java
    @Override
    public void save(@NotNull ConfigurationNode node, @Nullable GreetingsFlag save) throws IOException {
        Optional<Component> opMessage = save.getMessage();
        if(opMessage.isEmpty()){
            throw new IOException("Couldn't get message");
        }
        String componentAsString = GsonComponentSerializer.gson().serialize(opMessage.get());
        node.node("Message").set(componentAsString);
    }
```

This method saves the flag into the zone.

```java
    @Override
    public @NotNull GreetingsFlag load(@NotNull ConfigurationNode node) throws IOException {
        String message = node.node("Message").getString();
        if(message == null){
            throw new IOException("Couldn't get message");
        }
        Component component = GsonComponentSerializer.gson().deserialize(message);
        return new GreetingsFlag(component);
    }
```

This method loads the flag into the zone. 

```java
    @Override
    public boolean canApply(Zone zone) {
        return true;
    }
```

If your flag can only be applied to specific zones, then apply the checks here. In this case we are allowing all zones to accept the flag

```java
    @Override
    public Optional<GreetingsFlag> createCopyOfDefaultFlag() {
        return Optional.empty();
    }
```

This is to create the default flag, if the default flag is to not have the flag on a zone, then leave it as ``Optional.empty()``

### FlagListener

The flag listener is a simple Sponge event listener design to give your flag functionaility. 

So here is a example of how the greetings flag would work, this example shows the way flags are designed to be interacted with. 

```java

public class GreetingsListener {
    @Listener
    public void onPlayerMove(MoveEntityEvent event, @Getter("entity") Player player){
        if (event.originalPosition().toInt().equals(event.destinationPosition().toInt())) {
            //ignores this event if the player didn't move, but instead rotated
            return;
        }

        Optional<Zone> opPreviousZone = ZonePlugin
                .getZonesPlugin()
                .getZoneManager()
                .getPriorityZone(event.entity().world(), event.originalPosition());

        if(opPreviousZone.isPresent()){
            //player is already in a zone. No need to greet them unless they are coming from one zone to another, that is out of scope of this tutorial
            return;
        }

        Optional<Zone> opNextZone = ZonePlugin
                .getZonesPlugin()
                .getZoneManager()
                .getPriorityZone(event.entity().world(), event.destinationPosition());

        if(opNextZone.isEmpty()){
            //player is not moving into a zone, ignore this flag
            return;
        }

        Zone zone = opNextZone.get();
        Optional<PreventMonsterFlag> opFlag = zone.getFlag(PluginFlagTypes.GREETINGS);
        if(opFlag.isEmpty()){
            //not got the greetings flag, no message required
            return;
        }

        // gets the flag -> then gets the message -> then if the message is present -> send that message to the player
        opFlag.get().getMessage().ifPresent(message -> player.sendMessage(message));
    }
}
```




