# Obtaining
If you're installing LibreLogin on Paper, you'll also need protocollib.


You can obtain the plugin from the following sources:
  - [Github Releases](https://github.com/MiguVerse/LibreLoginNext/releases)
  - [SpigotMC page](https://www.spigotmc.org/resources/librelogin-bungee-velocity.101040/)

# Installation

Turn off the proxy. 

Download the jar file and place it in your plugins folder.

Start the proxy.

A message like this will print to the console:
```
[22:27:51 INFO] [libreloginnext]: Loading configuration...
[22:27:51 WARN] [libreloginnext]: !! A new configuration was generated, please fill it out, if in doubt, see the wiki !!
```

**Configure the config.conf file generated in the plugin's folder.**
**The configuration includes comments, to help you configure the plugin.**

# Limbo
You need to choose and secure your Limbo. Most people use standard Minecraft servers as a limbo, this is insecure, overkill, and can't hold many players.
I recommend [PicoLimbo](https://picolimbo.quozul.dev/) for a lightweight future-proof limbo, and [Limbo](https://www.spigotmc.org/resources/limbo-standalone-server-lightweight-solution-for-afk-or-waiting-rooms-in-your-server-network.82468/) for a full-featured and well-established limbo.

# Migration
**This is an essential step so that your players do not lose their data.**

## Migrating from an Offline Mode server that didn't have any authorization plugin
[CRACKED UUID creator is probably the best choice for you.](https://github.com/MiguVerse/LibreLoginNext/wiki/UUID-Creators#cracked)
## Migrating from an Online Mode server
[MOJANG UUID creator is probably the best choice for you.](https://github.com/MiguVerse/LibreLoginNext/wiki/UUID-Creators#mojang)
## Migrating from authorization plugin
Please refer to [[Database Migration]]<br>
It would be best if you used RANDOM as your UUID creator.
# What comes next?
Now you should be ready to go, thanks for choosing LibreLogin as your authorization plugin.
I recommend you to read other articles on the wiki so that you can explore all of LibreLogin's possibilities.
