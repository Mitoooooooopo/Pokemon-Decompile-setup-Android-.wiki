now since all necessary tools are installed we can download the pokemon repo and configure it so you can start creating your rom hacks 

# Cloning the repo
run 

```
git clone https://github.com/pret/pokefirered
```
This will clone the Pokémon FireRed decompilation repository 

once it's finished 

# Built and install agcc 
Run the following commands:

```
git clone https://github.com/pret/agbcc
```
```
cd agbcc
```
```
./build.sh
./install.sh ../pokefirered
```

Building agbcc may take a long time. This is completely normal.
Once the installation finishes, return to the home directory:

```
cd ..
```

run 
```
ls
```

You should now see 2 folders agbcc and pokefirered 

# Building Pokemon 
Enter the repository directory:

```
cd pokefirered 
```
Now your inside the pokemon directory 

run:
```
make
```

The first build will take a long time to complete. Future builds will usually be much faster.
Once the build succeeds, you should see a file named
pokefirered.gba in the directory 
That means you successfully set up pokemon decompile project on Android 
your ready to create your pokemon Rom hacks 


# Normal startup workflow

After completing setup, this is the normal workflow for opening your project again:

open Termux app 

Login in to alpine with 

```
proot-distro login alpine 
```

Open project directory 

```
cd pokefirered 
```

Then do your changes 

Run 

```
make
```
To build the rom with your changes 

