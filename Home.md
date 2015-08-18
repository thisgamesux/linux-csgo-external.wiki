Welcome to the linux-csgo-external wiki!

### Small tutorial (tested under Ubuntu 15.04)

`git clone https://github.com/thisgamesux/linux-csgo-external/`  
`cd linux-csgo-external/`  
`cmake`  
`make`

If you have an error related to `include bits/c++config.h`, install this :  
`sudo apt-get install gcc-4.9-multilib g++-4.9-multilib`  
and rerun  
`make`  

`sudo ./csgo_external`  
launch CS-GO (can be launched before, it works too)

You now have wall-hack during games, blue are your teammates, red are ennemies
You have to relaunch the hack if you exit CS-GO.
