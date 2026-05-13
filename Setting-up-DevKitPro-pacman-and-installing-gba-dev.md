# s inside proot environment 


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
Decompress 

```
unzstd devkitpro-keyring.pkg.tar.zst
```


