* ## CLUSTERING OF SUB SYSTEM


![screenshot 20](https://user-images.githubusercontent.com/42494834/45549039-f951b000-b843-11e8-86a2-3e8665c76453.png)


## SUB SYSTEMS LIST

1)Controlling unit                                                                                                            
2)Launching  unit                                                                                                  
3)Power supply unit                                                                                                     
4)Locomotary Unit                                                                                                      



## INTERACTIONS BETWEEN THE SUBSYSTEMS


### 1) CONTROLLING UNIT


|CONTROLLING UNIT|  |LAUNCHING UNIT|POWER SUPPLY UNIT |LOCOMOTORY UNIT|
|------------|--|--------------|------------------|---------------|
| | MATERIAL |0|0|0|
| |DATA|1|1|1|
| |ENERGY|0|0|0|
| |SPATIAL ARRANGEMENT|0|0|0|

### JUSTIFICATION

CONTROLLING UNIT to POWER SUPPLY UNIT (DATA) – Data transfer take place between controlling unit and power supply unit  when the joy stick unit is commands to do so.

CONTROLLING UNIT to LOCOMOTARY UNIT (DATA) – Data transfer take place between controlling unit and locomotory  unit  when the joy stick unit is commands to move.

CONTROLLING UNIT TO LAUNCHING UNIT (DATA) -  Data transfer take place between controlling unit and launching  unit  when the controlling unit is commands to launch.

### 2) LAUNCHING UNIT 

|LAUNCHING UNIT| |CONTROLLING UNIT| POWER SUPPLY UNIT| LOCOMOTARY UNIT|
|--------------|-|---------------|------------------|----------------|
| |MATERIAL|0|0|0|
| |DATA|1|0|0|
| |ENERGY|0|1|1|
| |SPATIAL ARRANGEMENT|0|1|1|

### JUSTIFICATION

LAUNCHING UNIT TO CONTROLING UNIT (DATA) - Controlling unit commands the launching unit to launch. Hence there is data floow.

LAUNCHING UNIT TO POWER SUPPLY UNIT (ENERGY) - Launching unit draws power (energy) from the power supply unit to launch.

LAUNCHING UNIT TO POWER SUPPLY UNIT (SPATIAL) - Power supply unit and the launching unit are fixed besides.

LAUNCHING UNIT TO LOCOMOTARY UNIT (SPATIAL) - Locomotary unit and the launching unit are fixed besides.


### 3) POWER SUPPLY UNIT

|POWER SUPPLY|   |LAUNCHING UNIT| CONTROLLING UNIT| LOCOMOTARY UNIT|
|------------|---|--------------|--------------|----------------|
| |MATERIAL|0|0|0|
| |DATA|0|1|0|
| |ENERGY|1|0|1|
| |SPATIAL ARRANGEMENT|0|0|0|

### JUSTIFICATION

POWER SUPPLY UNIT TO CONTROLLING UNIT (DATA) - Command the system to move and launch the balls is done by controlling    
                                               using the power supply.

POWER SUPPLY UNIT TO LAUNCHING UNIT(ENERGY) - Power supply unit supplies the power to the launching unit to launch the TT 
                                               balls.

POWER SUPPLY TO LOCOMOTARY UNIT(ENERGY) - The power supply unit supplies the power to the locomotary unit to move the toy.


### 4) LOCOMOTARY UNIT


|LOCOMOTARY UNIT|   |LAUNCHING UNIT| CONTROLLING UNIT| POWER SUPPLY UNIT|
|---------------|---|--------------|---------------|-----------------|
| |MATERIAL|0|0|0|
| |DATA|0|1|0|
| |ENERGY|0|0|1|
| |SPATIAL ARRANGEMENT|1|0|1|


### JUSTIFICATION

LOCOMOTARY UNIT TO CONTROLLING UNIT(DATA) - Command the system to move by controlling unit.

LOCOMOTARY TO POWER SUPPLY UNIT (ENERGY) - Power supply unit supplies power to locomotary unit for moving.

LOCOMOTARY UNIT TO LAUNCHING UNIT (SPATIAL ARRANGEMENT) - As launching unit is placed above the locomotary unit.

LOCOMOTARY UNIT TO POWER SUPPLY UNIT(SPATIAL ARRANGEMENT) - As power supply unit(battery) is placed in the system.


                                        

