# Debian based distro users

Do yourself a favor and don't install wine from the official distro's repository. Go to the wine wiki and add the repository for your distro. The packages in the distro repositories are out of date. Also install winetricks.

[Wine Wiki - Debian](https://wiki.winehq.org/Debian)

[Wine Wiki - Ubuntu](https://wiki.winehq.org/Ubuntu)

-------------------------

**Required steps on Debian based distros (example for Debian Bullseye)**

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

**Install winetricks (Debian based distro users only)**

Download the latest winetricks script, move it to /usr/bin and make it executable:

```
wget  https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
sudo mv winetricks /usr/local/bin/
sudo chmod +x /usr/local/bin/winetricks
```

-------------------------

# Install the package

Download the package from the releases tab and install it:

Arch users will have to install steamcmd from the aur before attempting to install the package.

- Arch based distro:

```
sudo pacman -U /path/to/isrsrv-script-1.0-1-x86_64.pkg.tar.zst
```

- Debian based distro:

```
sudo apt install /path/to/isrsrv-server_1.0-1_amd64.deb
```

All the required packages are listed as dependacies in the script package and they will be installed automaticaly

-------------------------

# Login to the isrsrv user and start the script configuration

```
sudo -i -u isrsrv
isrsrv-script install
```

-------------------------

[[Home]]

-------------------------