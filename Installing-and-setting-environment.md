## Termux 
termux is the place where we do everything it's mandatory 

# Installing Termux

Do Not Install termux from playstore as it contains a outdated version 

Download The latest version of Termux from here :
https://f-droid.org/en/packages/com.termux/

Once installed open the application 
And grand the application any permissions it request

Then in the terminal run following command.

```
pkg update && pkg upgrade 
```

After that update finish run 
```
termux-setup-storage
```

this command will make the app to ask storage permissions. allow it 
this is required to transfer the pokemon rom you compile later, into your device internal storage 

## proot-distro
It create a virtual linux environment. We need it to install and run decompile project and porymap efficiently 

# Installing and setting up proot
In Termux run the following command 

```
pkg install proot-distro 
```
after installation run 
```
proot-distro install alpine
```
this installs alpine linux once installed you should be able to login in to your proot environment by running 

```
proot-distro login alpine 
```

Once inside alpine run
```
apk update && apk upgrade 
```
Now proot is successfully installed if you also want to install porymap makesure to install X11

## X11 
This is a display service for termux 
this is required to run porymap as without this porymap wouldn't be able to connect to a valid display 
You can skip this if you don't want to use porymap at all. (eg. If you don't want to edit maps and work with the code directly,)


# Installing the X11 app
Go to 

https://github.com/termux/termux-x11

and get the apk suited for your architecture and then install it 

open the app once to grand permissions and exit 
next is installing the termux binary for X11 

# Installing X11 Termux binary 

open Termux and run the following command 

```
pkg install x11-repo && pkg install termux-x11-nightly
```
