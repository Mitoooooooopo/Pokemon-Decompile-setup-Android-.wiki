Now we can finally install porymap on android 

Make Sure to follow this instructions only if you successfully managed to setup the decompile project 

# Open Termux and log into alpine 

Open Termux and log into alpine 

```
proot-distro login alpine 
```

# Install qt packages and runtime libraries 
Inside Alpine, install the required Qt packages:
```
apk add qt6-qtdeclertive 
```
```
apk add qt6-chart 
```
These packages are required for running Porymap.

# Get porymap binary 

open your web browser 
Go to 

https://github.com/Mitoooooooopo/porymapi8

From the latest release download the 
```
porymap-alpine-aarch64-musl
```
file 

# Tranfer it into your alpine 

Inside Alpine, run:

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
First, exit Alpine:
```
exit
```

Now start the X11 server:

```
termux-x11 :0 &
export DISPLAY=:0
```

If a 5-digit number appears, the X11 service started successfully.

# Starting Porymap 
Re login to alpine with shared temporary storage 

```
proot-distro login alpine --shared-tmp
```
the '--shared-tmp' flag is required every time you want to use Porymap.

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


## Starting Porymap Again Later 

After completing the setup once, you do not need to reinstall anything again.
Whenever you want to use Porymap later, follow these steps.

# Open Termux:
Start the X11 server 
```
termux-x11 :0 &
export DISPLAY=:0
```

# login into alpine 

```
proot-distro login alpine --shared-tmp
```

# Configure Display Variables
Run:
```
export DISPLAY=:0
export QT_SCALE_FACTOR=0.8
export QT_AUTO_SCREEN_SCALE_FACTOR=1
```


# Run Porymap 
```
./porymap-alpine-aarch64-musl
```

## Closing porymap properly 
Close porymap properly clicking on build in exit button of porymap UI 

Then return to Termux 
Inside alpine run 
```
exit
````

This exits the Alpine environment

Next would be stopping X11 service 

Run 
```
pkill termux-x11
```
This stops The X11 server then cleanly exit termux by running 

```
exit
```




