# Getting started

1. Download `PermissifySpigot.jar` from [Releases](https://github.com/ifydev/Permissify/releases), choosing v1.1.0 when available.
2. Use Spigot 26.3 and the Java runtime required by that server. Permissify targets Java 25 bytecode.
3. Put the JAR in your server's `plugins` folder. The API is bundled.
4. Start the server to generate `plugins/Permissify/config.yml`.
5. Stop the server before editing storage settings, then restart.

SQLite is the default. See [[Configuration]] for MySQL.

## First group

Run in the server console, without leading slashes:

```text
permissify group create member Member &f &f f
permissify group addpermission member example.permission
permissify group default member
permissify player addgroup Innectic member
```

Replace the player name and permission with your own. Group creation takes a name, display name, prefix, suffix and chat color. Each argument is one word; `&f` can provide a prefix or suffix with no visible text.

The default group is assigned when permissions are applied to a player with no active groups.

Player names match exactly, ignoring case. Targets must be online or already known to the server.

## Administration

From the console:

```text
permissify superadmin grant Innectic
permissify superadmin remove Innectic
```

Superadmin bypasses Permissify management-command checks. It does not automatically grant every other plugin's permissions. Give it only to trusted administrators.

Other players need `permissify.basic` and the specific [[command permission|Command-Permissions]]. RCON requires `allow-rcon: true`.

## Building

Use `./gradlew clean build`, or `gradlew.bat clean build` on Windows. A Java 25 toolchain is configured.

Install `Spigot/build/libs/PermissifySpigot.jar`. The standalone API is `API/build/libs/PermissifyAPI-1.1.0.jar`.
