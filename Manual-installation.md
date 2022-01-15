**Required packages**

- xvfb

- rsync

- tmux

- wine

- winetricks

- steamcmd

- curl

- wget

- cabextract

- postfix (optional for email notifications. When asked for configuration type you can select no configuration)

- zip (optional but required if using the email feature)

-------------------------

**Debian based distro users**

Do yourself a favor and don't install wine from the official distro's repository. Go to the wine wiki and add the repository for your distro. The packages in the distro repositories are out of date. Also install winetricks.

[Wine Wiki - Debian](https://wiki.winehq.org/Debian)

[Wine Wiki - Ubuntu](https://wiki.winehq.org/Ubuntu)

-------------------------

**Example for Debian**

Enable 32 bit packages (if you haven't already):

```
sudo dpkg --add-architecture i386
```

Download and install the repository key:

```
wget -nc https://dl.winehq.org/wine-builds/winehq.key
sudo apt-key add winehq.key
```

Create and open the following file with an editor: 

```
/etc/apt/sources.list.d/winehq.list
```

Add the following line for Debian Bullseye:

```
deb https://dl.winehq.org/wine-builds/debian/ bullseye main
```

Update the packages: 

```
sudo apt update
```

-------------------------

**Install winetricks**

Download the latest winetricks script, move it to /usr/bin and make it executable:

```
wget  https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
sudo mv winetricks /usr/local/bin/
sudo chmod +x /usr/local/bin/winetricks
```

-------------------------

**Install the required packages**

```
sudo apt-get install bash coreutils sudo grep sed gawk curl rsync findutils cabextract unzip p7zip wget tmux postfix zip jq libpam-systemd steamcmd winehq-stable
```

-------------------------

**Installation:**

Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/isrsrv-script
```


Copy the two isrsrv scripts to /usr/bin

```
cp ./isrsrv-script.bash /usr/bin/isrsrv-script
cp ./isrsrv-commands.bash /usr/bin/isrsrv-commands
```

Create the isrsrv user

```
useradd --system -g isrsrv -d /srv/isrsrv/ -s /bin/bash isrsrv
```

Create the folder structure for the server:

```
mkdir -p /srv/isrsrv/{server,config,updates,backups,logs,tmpfs}
mkdir -p /srv/isrsrv/.config/systemd/user
```

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/isrsrv/.config/systemd/user/
cp ./*.timer /srv/isrsrv/.config/systemd/user/
```

Copy the bash profile to the isrsrv directory

```
cp ./bash_profile /srv/isrsrv/.bash_profile
```

Give file permissions to the user

```
chown -R isrsrv:isrsrv /srv/isrsrv
```

Start the user service and enable linger

```
loginctl enable-linger isrsrv
systemctl start user@$(id -u isrsrv).service
```

Login to the isrsrv user and start the script configuration

```
sudo -i -u isrsrv
isrsrv-script install
```

-------------------------

[[Home]]

-------------------------