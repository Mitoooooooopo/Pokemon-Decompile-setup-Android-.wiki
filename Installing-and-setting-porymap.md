Now we can finally install porymap on android 

Make Sure to follow this instructions only if you successfully managed to setup the decompile project 

open Termux 

Login in to alpine 

```
proot-distro login alpine 
```

# Install qt packages and runtime libraries 

```
apk add qt6-qtdeclertive 
```
```
apk add qt6-chart 
```

# Get porymap binary 

open your web browser 
Go to 

https://github.com/Mitoooooooopo/porymapi8

From the latest release download the 
```
porymap-alpine-aarch64-musl
```
file 

Tranfer it into your alpine 
By running 

```
cp -r /storage/emulated/0/Download/porymap-alpine-aarch64-musl . 
```
(If it's not downloaded in standard download folder Make sure to replace the path with wherever you actually downloaded the file)

Then check by running ls that the file is present in your directory along with abgcc and pokefirered if yes 
Then make the binary executable 

# Make the binary executable 
Run:

```
chmod +x porymap-alpine-aarch64-musl
```
This will make the binary file a real executable now we have to set the X11 server before launching porymap 

# Setting the X11 Display server 
Exit the proot environment by running 
```
exit
```

Now run 

```
termux-x11 :0 &
export DISPLAY=:0
```

If it gives a 5 digit number the service started 

Now re login to proot distro with 

```
proot-distro login alpine --shared-tmp
```
the '--shared-tmp' flag is needed everytime when you use porymap 

inside alpine run 

```
export DISPLAY=:0
export QT_SCALE_FACTOR=0.8
export QT_AUTO_SCREEN_SCALE_FACTOR=1
```

Then run 

```
./porymap-alpine-aarch64-musl
```

If it succeds press the back button of your phone makesure Termux runs in background 

Open the Termux:X11 App you downloaded earlier you should now see porymap running 
