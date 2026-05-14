now since all necessary tools are installed we can download the pokemon repo and configure it so you can start creating your rom hacks 

# Cloning the repo
run 

```
git clone https://github.com/pret/pokefirered
```

This will clone the firered repository in a few minutes 

once it's finished 

# Built and install agcc 
Run 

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

this will take a long amount of time to complete buliding it's completely normal 


once it builds and install into firered

get back to home directory by running 

```
cd ..
```

run 
```
ls
```

You should now see 2 folders agbcc and pokefirered 

# Building Pokemon 
Run:

```
cd pokefirered 
```
Now your inside the pokemon directory 

run:
```
make
```

This will Also take a long amount of time to build but don't worry it will only take this long for first build 

once it succed you should see 
pokefirered.gba in the directory 

That means your ready to create your pokemon Rom hacks 


