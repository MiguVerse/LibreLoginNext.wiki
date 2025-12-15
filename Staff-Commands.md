# libreloginnext
`/libreloginnext <subcommand>` - Needs subcommand - Permission per subcommand

## Reload
`/libreloginnext reload <subcommand>` - Needs subcommand - Permission per subcommand

### Configuration
`/libreloginnext reload configuration` - Reloads the configuration - **libreloginnext.reload.configuration**

### Messsages
`/libreloginnext reload messages` - Reload the messages - **libreloginnext.reload.messages**

## User
`/libreloginnext user <subcommand>` - Needs subcommand - Permission per subcommand

### Info
`/libreloginnext user info <name>` - Shows information (UUID, Premium UUID, Join Date and Last Seen) about user - **libreloginnext.user.info**

### Migrate
`/libreloginnext user migrate <name> <newName>` - Migrates data to a new name, disables autologin if it was enabled. - **libreloginnext.user.migrate**

### Unregister
`/libreloginnext user unregister <name>` - Unregisters the user, if someone registers on this name again, they will keep the stuff (inventories, plugin data, etc.) from the old player. - **libreloginnext.user.unregister**

### Delete
`/libreloginnext user delete <name>` - Deletes the user. **WARNING: IF YOU DELETE AN USER, THEIR DATA WILL BE LOST FOREVER. CONSIDER USING UNREGISTER INSTEAD** - **libreloginnext.user.delete**

### Premium
`/libreloginnext user premium <name>` - Enables autologin for a player - **libreloginnext.user.premium**

### Cracked
`/libreloginnext user cracked <name>` - Disables autologin for a player - **libreloginnext.user.cracked**

### Register
`/libreloginnext user register <name> <password>` - Registers an user with the specified name and password - **libreloginnext.user.register**

### Login
`/libreloginnext user login <name>` - Logs in the supplied user (assuming the user is online and unauthorized) - **libreloginnext.user.login**

### 2FAOff
`/libreloginnext user 2faoff <name>` - Disables the user's 2FA - **libreloginnext.user.2faoff**

### PassChange
`/libreloginnext user pass-change <name> <password>` - Changes the user's password - **libreloginnext.user.pass-change**

### Alts
`/libreloginnext user alts <name>` - Shows other accounts that use the same IP, beware that in some cases even entire villages (consisting of hundreds of people) can have the same IP. - **libreloginnext.user.alts**

> The libreloginnext. permission node was changed from librepremium in version 0.25.1, if using older versions, use librepremium. instead
> For Alts it doesn't changed because it was added prior to the rename, in that case use libreloginnext.user.alts
> If you don't understand what this means, you probably don't need to care about it and just add both permission nodes to be safe (It's a workaround but for casual people it should be fine)