# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/isrsrv-script
```

Copy the two isrsrv scripts to /usr/bin

```
cp ./isrsrv-script.bash /usr/bin/isrsrv-script
cp ./isrsrv-commands.bash /usr/bin/isrsrv-commands
```

# User and folder structure creation

Create the isrsrv user

```
useradd --system -g isrsrv -d /srv/isrsrv/ -s /bin/bash isrsrv
```

Create the folder structure for the server:

```
mkdir -p /srv/isrsrv/{server,config,updates,backups,logs,tmpfs}
mkdir -p /srv/isrsrv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/isrsrv/.config/systemd/user/
cp ./*.timer /srv/isrsrv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the isrsrv directory

```
cp ./bash_profile /srv/isrsrv/.bash_profile
```

Give file permissions to the user

```
chown -R isrsrv:isrsrv /srv/isrsrv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger isrsrv
systemctl start user@$(id -u isrsrv).service
```

# User login and script configuration

```
sudo -i -u isrsrv
isrsrv-script install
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