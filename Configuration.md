## Config.yml
Currently no ingame configuration is available. please use the config file.

```yaml
# This is the debug level of the plugin. Dont change this unless requested.
debug: INFO
generalSettings:
  ==: pickMeUpGeneralSettings
  # The language file from the messages directory
  language: en_US
  # Check for updates 
  updateCheck: true
carrySettings:
  ==: pickMeUpCarrySettings
  # The force with which a entity will be thrown when the bar is full
  throwForce: 2.0
  # Allow to pickup entites which have also a entity as passenger
  allowStacking: false
mobSettings:
  ==: pickMeUpMobSettings
  # a list of mobs
  # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
  allowedMobs:
  - PIG
  - CHICKEN
  - RABBIT
  - RABBIT
  - WOLF
  - CAT
  - BOAT
  - SHEEP
  - PARROT
  - FOX
  # you require a permission as well to pickup a mob
  requirePermission: true
  # use the list from above as blacklist
  blacklist: false
worldSettings:
  ==: pickMeUpWorldSettings
  # Restrict worlds where entities can be picked up
  restrictWorlds: false
  # use the list below as blacklist
  blacklist: false
  # the world where entities can be picked up or not
  worlds:
  - world
```

## Permissions:
`pickmeup.reload` => Allows to reload the plugin\
`pickmeup.pickup.<entity_type>` => Allows to pickup a specific entity\
`pickmeup.bypass.nostack` => Allows to pickup an entity with a passenger even if the config does not allow it.