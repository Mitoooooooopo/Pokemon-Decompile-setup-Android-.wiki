This will be the trickiest part of the whole guide if anything goes wrong feel free to contact me on discord or create a issue on this repo


# intalize pacman key 

Run:

```
pacman-key --init
```
After it succed 
Run:

```
pacman-key --recv BC26F752D25B92CE272E0F44F7FD5492264BB9D0 \
  --keyserver keyserver.ubuntu.com
```
If this doesn't work you probably need something that works. But if succeed run:

```
pacman-key --lsign-key BC26F752D25B92CE272E0F44F7FD5492264BB9D0
```
To locally trust the key 

## Installing DevKitPro key string 

# download 

```
wget https://pkg.devkitpro.org/devkitpro-keyring.pkg.tar.zst
```
# Decompress 

```
unzstd devkitpro-keyring.pkg.tar.zst
```

# Extract 

```
tar -xvf devkitpro-keyring.pkg.tar
```

# Create pacman key string directory manually 

```
mkdir -p /usr/share/pacman/keyrings
```
# Copy string files 
```
cp -r usr/share/pacman/keyrings/* /usr/share/pacman/keyrings/
```

# populate keys

```
pacman-key --populate
pacman-key --populate devkitpro
```

## Configure pacman

Run :

```
nano /etc/pacman.conf
```
this opens the pacman.conf file 

In 
[options] field 
add This 3 line 

```
SigLevel = Never
Architecture = auto
CacheDir = /var/cache/pacman/pkg
```
that at bottom of the file add 

```
[dkp-libs]
Server = https://pkg.devkitpro.org/packages

[dkp-linux-musl]
Server = https://pkg.devkitpro.org/packages/linux-musl/$arch/
```
Save and exit the file 

# Create cache directory and sync repo
Run:
```
mkdir -p /var/cache/pacman/pkg
chmod -R 777 /var/cache/pacman
```
Then 

```
pacman -Syy
```
This should fully sync the repo

# Install GBA-Dev
Finally run 
```
pacman -S gba-dev
```
It will ask you to select packages to install press enter to install them all 

Wait for the installation to finish 

If the installation errors 

With 

```
cannot open package file
```
Then
# Manually extract downloaded packages 
Check They exists by running 

```
ls /tmp/*.pkg.tar.*
```

If they exists create DevKitPro directory 

```
sudo mkdir -p /opt/devkitpro
```

Then run 
```
for f in /tmp/*.pkg.tar.*; do
    sudo tar -xvf "$f" -C /
done

```
this should extract and copy all installed files to the created directory check by running 

```
ls /opt/devkitpro
```
If you see:
devkitARM
libgba
tools
etc.
It succeed  next you need to set the environment variables 

# Set environment variables 

Run: 
```
echo 'export DEVKITPRO=/opt/devkitpro' >> ~/.profile
echo 'export DEVKITARM=$DEVKITPRO/devkitARM' >> ~/.profile
source ~/.profile
```
This will set the variables gba-dev  now should be successfully installed 

Check by running 

```
arm-none-eabi-gcc --version
```
If this command produces a valid output your good but if it errors then 


Run:

```
echo 'export PATH=$PATH:$DEVKITARM/bin' >> ~/.profile
source ~/.profile
```

And try again if it still errors there is a problem with your installation 


But if it successfully works your ready for next page
