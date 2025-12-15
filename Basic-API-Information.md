LibreLoginNext offers a vast API, which allows you to fit LibreLoginNext exactly to your needs. If you are clueless about what something does, fill up an issue, and I will try to answer it ASAP.

> This is currently in development, actually we don't offer an API, this page is as reference based on the old LibreLogin API, but it will be updated soon.

# Obtaining
## Adding the repository
### Gradle (KTS):
```gradle
maven("https://jitpack.io")
```
### Gradle (Groovy):
```gradle
maven {
    url "https://jitpack.io"
}
```
### Maven:
```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```
## Adding the artifact
**Substitute \<version> for the version you want to depend on.** [You can browse available versions here](https://jitpack.io/#MiguVerse/LibreLoginNext). You can use release tags (e.g., `0.25.0`), branch names with `-SNAPSHOT` suffix (e.g., `master-SNAPSHOT`), or specific commit hashes.
### Gradle (KTS):
```gradle
compileOnly("com.github.MiguVerse:LibreLoginNext:<version>")
```
### Gradle (Groovy):
```gradle
compileOnly "com.github.MiguVerse:LibreLoginNext:<version>"
```
### Maven
```xml
<dependency>
  <groupId>com.github.MiguVerse</groupId>
  <artifactId>LibreLoginNext</artifactId>
  <version><version></version>
  <scope>provided</scope>
</dependency>
```

# I am writing a plugin for...

### Paper, Purpur, etc.
You must declare "LibreLoginNext" as a dependency in your plugin.yml. Then you can get the API instance:
```java
var api = ((LibreLoginNextProvider<Player, World>) Bukkit.getPluginManager().getPlugin("LibreLoginNext")).getLibreLoginNext();
```

### Velocity
You must declare "LibreLoginNext" as a dependency in your plugin annotation. Then you can get the API instance:
```java
var api = ((LibreLoginNextProvider<Player, RegisteredServer>) server.getPluginManager().getPlugin("LibreLoginNext").orElseThrow().getInstance().orElseThrow()).getLibreLoginNext();
```

## BungeeCord, Waterfall, Flamecord, etc.
You must declare "LibreLoginNext" as a dependency in your plugin.yml/bungee.yml. Then you can get the API instance:
```java
var api = ((LibreLoginNextProvider<ProxiedPlayer, ServerInfo>) getProxy().getPluginManager().getPlugin("LibreLoginNext")).getLibreLoginNext();
```

## multiple platforms.
You must get the LibreLoginNext plugin instance from your platform's plugin manager. Then you need to cast it into `LibreLoginNextProvider<?, ?>`

# Usage
All methods in the API are documented. Sources should be downloaded by your IDE, so you can just look into it.
For events, see [API Events](https://github.com/MiguVerse/LibreLoginNext/wiki/API-Events)

# Warnings
**If there is a feature that is contained in the implementation, but not in the API, please open up an issue and we will solve it**