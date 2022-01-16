This is optional. You can skip this and the script will use it's default values (discord integration being disabled).

-------------------------

# Using the script

Login to the isrsrv user, run the script and follow the instructions:

```
isrsrv install_discord
```

-------------------------

# Manual

Create the following file and add these lines to it based on your desired configuration (1 is true, 0 is false):

```
/srv/isrsrv/config/isrsrv-discord.conf
```

```
discord_update=1
discord_start=1
discord_stop=1
discord_crash=1
```

Then add your discord webhooks to the following file (each webhook has to be in it's own line):

```
/srv/isrsrv/config/discord_webhooks.txt
```

```
https://discord.com/api/webhooks/<first-long-string>
https://discord.com/api/webhooks/<second-long-string>
```

-------------------------

**Table of contents**

[[Features]]

[[Available commands]]

[[Required packages]]

[[Pre-installation (Arch based)]]

[[Pre-installation (Debian based)]]

[[Package based installation]]

[[Manual installation]]

[[Script configuration]]

[[Tmpfs configuration]]

[[Steam configuration]]

[[Discord configuration]]

[[Email configuration]]

[[Changelog]]

[[Nspawn]]

-------------------------