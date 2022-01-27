### Meta

>> zone.region.create.bounds.exact

This permission allows you to run the ``/zone create bounds exact <name>`` command which in tern allows you to create a zone between two points that you want to

>> zone.region.create.bounds.chunk

This permission allows you to run the ``/zone create bounds chunk <name>`` command which in tern allows you to create a zone between two points, however the region will be on the chunk edge

>> zone.region.info.basic

This permission allows you to run the ``/zone region info <zone id>`` command which in tern allows you to see the basic info of a zone

>> zone.region.info.show

This permission allows you to run the ``/zone region info <zone id> show bounds`` command which in tern shows the edge of the zone to you in the form of wool blocks

>> zone.region.leave

This permission allows you to run the ``/zone leave <zone id>`` command which in term allows you to leave a zone 

### Flag specific

#### Block place

>> zone.region.flag.block.interaction.place.enable

This permission allows you to run the ``/zone region flag <zone id> interaction block place set <enabled/disabled>`` command which in tern sets the flag for block placement to enabled/disabled status 

>> zone.region.flag.block.interaction.place.view

This permission allows you to run the ``/zone region flag <zone id> interaction block place view`` command which in tern shows the details of the block placement flag

>> zone.region.flag.block.interaction.place.group

This permission allows you to run the ``/zone region flag <zone id> interaction block place set group <group id>`` which in tern changes the group that can place blocks in your zone

#### Block break

>> zone.region.flag.block.interaction.break.enabled

This permission allows you to run the ``/zone region flag <zone id> interaction block break set <enabled/disabled>`` command which in tern allows you to set the status of if block break flag is enabled

>> zone.region.flag.block.interaction.break.view

This permission allows you to run the ``/zone region flag <zone id> interaction block break view`` command which allows you to view the info of the block break flag

>> zone.region.flag.block.interaction.break.group

This permission allows you to run the ``/zone region flag <zone id> interaction block break set group <group id>`` command which sets the group that can break blocks even when the flag is enabled

#### Door interaction

>> zone.region.flag.door.interaction.enable

This permission allows you to run the ``/zone region flag <zone id> interaction door set enable`` command which in tern allows you to change the enabled status of the door interaction flag

>> zone.region.flag.door.interaction.view

This permission allows you to run the ``/zone region flag <zone id> interaction door view`` command which in tern allows you to see the info about the door interaction flag

>> zone.region.flag.door.interaction.set.group

This permission allows you to run the ``/zone region flag <zone id> interaction door set group <group id>`` command which in tern allows you to set the group that can interact with doors

#### Interaction Itemframe

>> zone.region.flag.itemframe.interaction.break.enable

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe set enabled`` command which in tern allows you to set the enabled status on the itemframe protection flag

>> zone.region.flag.itemframe.interation.break.view

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe view`` command which in tern allows you to view the info of the itemframe protection flag

>> zone.region.flag.itemframe.interaction.break.group

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe set group <group id>`` command which in tern sets the group which can interact with itemframes 

### Member

>> zone.region.flag.member.group.change

This permission allows you to run the ``zone region member <zone id> change <player> <group id>`` which sets the group that the specified player is in

>> zone.region.flag.member.group.view

This permission allows you to run the ``zone region members <zone id> <group id>`` which shows the players within the specified group

### Messages

#### Greetings

>> zone.region.flag.greetings.set.message

This permission allows you to run the ``zone region flag <zone id> greetings set message <message>`` which sets the message that will display when anyone enters

>> zone.region.flag.greetings.view

This permission allows you to run the ``zone region flag <zone id> greetings view`` which view the info of the greetings flag

>> zone.region.flag.greetings.remove

This permission allows you to run the ``zone region flag <zone id> greetings remove`` which removes the message of the zone

#### Leaving

>> zone.region.flag.leaving.set.message

This permission allows you to run the ``zone region flag <zone id> leaving set message <message>`` which sets the message that will display when anyone leaves

>> zone.region.flag.leaving.view

This permission allows you to run the ``zone region flag <zone id> leaving view`` which view the info of the leaving flag

>> zone.region.flag.leaving.remove

This permission allows you to run the ``zone region flag <zone id> leaving remove`` which removes the message of the zone

### Entry

#### Players entry

>> zone.region.flag.entry.player.enable

This permission allows you to run the ``zone region flag <zone id> entry player set enabled`` which sets the enabled status on the player entry flag

>> zone.region.flag.entry.player.view

This permission allows you to run the ``zone region flag <zone id> entry player view`` which displays the info of the player entry flag

>> zone.region.flag.entry.player.set.group

This permission allows you to run the ``zone region flag <zone id> entry player set group <group id>`` which sets the group that is allowed into the zone

#### Monsters entry

>> zone.region.flag.entry.monster.enable

This permission allows you to run the ``zone region flag <zone id> entry monster set enabled`` which sets the enabled status of the monster entry flag

>> zone.region.flag.entry.monster.view

This permission allows you to run the ``zone region flag <zone id> entry monster view`` which allows you to view the info of the flag

### Damage

#### Attack

>> zone.region.flag.damage.attack.enable

This permission allows you to run the ``zone region flag <zone id> damage attack set enabled`` which allows you to set the enabled status of the attack damage flag

>> zone.region.flag.damage.attack.view

This permission allows you to run the ``zone region flag <zone id> damage attack view`` which allows you to see the info of the attack damage flag

>> zone.region.flag.damage.attack.set.group

This permission allows you to run the ``zone region flag <zone id> damage attack set group`` which allows you to set the group that will be invunerable to damage

#### Fall

>> zone.region.flag.damage.fall.enable

This permission allows you to run the ``zone region flag <zone id> damage attack set enable`` which allows you to set the enabled status of the flag

>> zone.region.flag.damage.fall.view

This permission allows you to run the ``zone region flag <zone id> damage attack view`` which allows you to see the info of the damage fall flag

>> zone.region.flag.damage.fall.set.group

This permission allows you to run the ``zone region flag <zone id> damage attack set group <group id>`` which allows you to set the group which doesn't take fall damage


# More to come



### Override

#### Meta

>> zone.override.region.info.basic

This permission allows you to run the ``zone region info <zone id>`` on zones other then ones you are a owner of

>> zone.override.region.info.show

This permission allows you to run the ``zone region info <zone id> show bounds`` on zones other then ones you are a owner of

#### Block placement

>> zone.override.region.flag.block.interaction.place.enable

This permission allows you to run the ``/zone region flag <zone id> interaction block place set <enabled/disabled>`` on zones other then the ones you own

>> zone.override.region.flag.block.interaction.place.view

This permission allows you to run the ``/zone region flag <zone id> interaction block place view`` command on zones other then the ones you own

>> zone.override.region.flag.block.interaction.place.group

This permission allows you to run the ``/zone region flag <zone id> interaction block place set group <group id>`` command on zones other then the ones you own 

#### Block break

>> zone.override.region.flag.block.interaction.break.enable

This permission allows you to run the ``/zone region flag <zone id> interaction block break enable`` command on zones other then the ones you own

>> zone.override.region.flag.block.interaction.break.view

This permission allows you to run the ``/zone region flag <zone id> interaction block break view`` command on zones other then the ones you own

>> zone.override.region.flag.block.interaction.break.group

This permission allows you to run the ``/zone region flag <zone id> interaction block break set group <group id>`` command on zones other then the ones you own

>> zone.override.region.flag.door.interaction.enable

This permission allows you to run the ``/zone region flag <zone id> interaction door set enabled`` command on zones other then the ones you own

>> zone.override.region.flag.door.interaction.view

This permission allows you to run the ``/zone region flag <zone id> interaction door view`` command on zones other then the ones you own

>> zone.override.region.flag.door.interaction.set.group

This permission allows you to run the ``/zone region flag <zone id> interaction door set group <group id>`` command on zones other then the ones you own

>> zone.override.region.flag.itemframe.interaction.break.enable

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe set enabled``  command on zones other then the ones you own

>> zone.override.region.flag.itemframe.interaction.break.view

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe view``  command on zones other then the ones you own

>> zone.override.region.flag.itemframe.interaction.break.group

This permission allows you to run the ``/zone region flag <zone id> interaction itemframe set group <group id>``  command on zones other then the ones you own

>> zone.override.region.flag.member.group.change

This permission allows you to run the ``zone region member`` command on zones other then the ones you own

>> zone.override.region.flag.member.group.view

This permission allows you to run the ``zone region members`` command on zones other then the ones you own

>> zone.override.region.flag.greetings.set.message

This permission allows you to run the ``zone region flag <zone id> greetings set message <message>`` on zones other then the ones you own

>> zone.override.region.flag.greetings.view

This permission allows you to run the ``zone region flag <zone id> greetings view`` on zones other then the ones you own

>> zone.override.region.flag.greetings.remove

This permission allows you to run the ``zone region flag <zone id> greetings remove`` on zones other then the ones you own

>> zone.override.region.flag.leaving.set.message

This permission allows you to run the ``zone region flag <zone id> leaving set message <message>`` on zones other then the ones you own

>> zone.override.region.flag.leaving.view

This permission allows you to run the ``zone region flag <zone id> leaving view`` on zones other then the ones you own

>> zone.override.region.flag.leaving.remove

This permission allows you to run the ``zone region flag <zone id> leaving remove`` on zones other then the ones you own

>> zone.override.region.flag.entry.player.enable

This permission allows you to run the ``zone region flag <zone id> entry player enabled`` on zones other then the ones you own

>> zone.override.region.flag.entry.player.view

This permission allows you to run the ``zone region flag <zone id> entry player view`` on zones other then the ones you own

>> zone.override.region.flag.entry.player.set.group

This permission allows you to run the ``zone region flag <zone id> entry player set group`` on zones other then the ones you own

>> zone.override.region.flag.entry.monster.enable

This permission allows you to run the ``zone region flag <zone id> entry monster enabled`` on zones other then the ones you own

>> zone.override.region.flag.entry.monster.view

This permission allows you to run the ``zone region flag <zone id> entry monster view`` on zones other then the ones you own

>> zone.override.region.flag.damage.attack.enable

This permission allows you to run the ``zone region flag <zone id> damage attack set enabled`` command on zones other then the ones you own

>> zone.override.region.flag.damage.attack.view

This permission allows you to run the ``zone region flag <zone id> damage attack view`` command on zones other then the ones you own

>> zone.override.region.flag.damage.attack.set.group

This permission allows you to run the ``zone region flag <zone id> damage attack set group`` command on zones other then the ones you own 

>> zone.override.region.flag.damage.fall.enable

This permission allows you to run the ``zone region flag <zone id> damage fall enable`` command on zones other then the ones you own

>> zone.override.region.flag.damage.fall.view

This permission allows you to run the ``zone region flag <zone id> damage fall view`` command on zones other then the ones you own

>> zone.override.region.flag.damage.fall.set.group

This permission allows you to run the ``zone region flag <zone id> damage fall set group <group id>`` command on zones other then the ones you own

### Bypass

>> zone.bypass.interaction.door

This permission allows you to interact with doors in zones even if the door interaction flag is enabled and you are not part of the group

>> zone.bypass.interaction.block.place

This permission allows you to place blocks in zones even if the block placement flag is enabled and you are not part of the group

>> zone.bypass.interaction.block.break

This permission allows you to break blocks in zones even if the block break flag is enabled and you are not part of the the group

>> zone.bypass.interaction.itemframe

This permission allows you to interact with itemframes in zones even if the itemframe interaction flag is enabled and you are not part of the group

>> zone.bypass.damage.fall

This permission prevents fall damage in all zones even if the fall damage flag is enabled and you are not part of the group

>> zone.bypass.damage.attack

This permission prevents damage from attack in all zones even if the attack damage flag is enabled and you are not part of the group

>> zone.bypass.entry

This permission allows you to enter any zone, even if the player entry flag is enabled and you are not part of the group
