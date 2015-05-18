# Create a new configuration

![](https://cloud.githubusercontent.com/assets/1575332/7685382/2be218f8-fd8e-11e4-90f2-6cb0d92fc7e6.png)

_Right click on the project > Properties_ 

![](https://cloud.githubusercontent.com/assets/1575332/7685358/12459244-fd8e-11e4-81be-3686d7ac9a77.png)

_C/C++ Build > Manage Configurations_

![](https://cloud.githubusercontent.com/assets/1575332/7685359/13f41034-fd8e-11e4-9bf3-b35cfbe0471c.png)

_New..._

![](https://cloud.githubusercontent.com/assets/1575332/7685360/156754f8-fd8e-11e4-8099-7a524bb4c76d.png)

Fill the name and the description, by copying settings from an existing configuration.

![](https://cloud.githubusercontent.com/assets/1575332/7685364/18ea2b3c-fd8e-11e4-818a-097bf9116234.png)

The new configuration is now available. Click on OK.

#Modify the compilation settings

_Properties > C/C++Build > Settings_

Select the configuration, and modify the compilation settings. Click on OK once it's done.

#Compile

Select the compilation (arrow near the _Build_ "hammer").
Click on the _Build_ "hammer" to compile.

#Compile using a terminal

Once these steps done, you can compile the project from the terminal. Don't forget to repeat the [compilation procedure](Create-new-compilation-settings#compile) before each time you add classes or new files.

In the lpaggreg directory:

###Compile
```
$cd [name of the new compilation configuration]
$make
```

###Clean
```
$cd [name of the new compilation configuration]
$make clean
```
