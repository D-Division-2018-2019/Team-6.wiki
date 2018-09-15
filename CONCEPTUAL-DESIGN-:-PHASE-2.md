# CONCEPTUAL DESIGN : PHASE 2


* ## OBJECTIVES 

1)Safety.
 
2)Portability.

3)Battery sizing.

4)Aesthetics

* ## WEIGHTAGE

Objectives| weightage |
----------|-----------|
 Safety |10|
Portability |7|
Battery sizing|5|
Aesthetics |3|

* ## CONCEPTUAL DESIGN


 ### DESIGN 1


![img_20180909_134748](https://user-images.githubusercontent.com/42380787/45262773-2d3f6680-b43b-11e8-9c4a-8f6ce30b15c8.jpg)


* Uses general wheels for moving.
* For launching the balls foam 
  wheels mechanism is used.
* The TT Balls are stored in the 
  cylinderical container.
* One ball is taken at a time from 
  the container by using lift 
  mechanism which is achieved by 
  using pear shaped cam mechanism.



 ### DESIGN 2


![img_20180909_120935](https://user-images.githubusercontent.com/42380787/45262789-7e4f5a80-b43b-11e8-810c-bb52c5e006fb.jpg)


* Uses Metal hexapod for moving in 
  rough surface (terrain movable)
* Helical pipe is used for storing 
  TT balls
* Geneva wheel mechanism is used 
  for taking 1 ball at a time.
* Snail drop cam mechanism with 
  spring is used for launching the 
  TT Balls


 ### DESIGN 3

![img_20180911_200529](https://user-images.githubusercontent.com/42380787/45367205-5cea9c00-b5fe-11e8-93cb-43434cb4bc38.jpg)


* Uses C Shaped wheels for moving.
* The funnel shaped container is 
  used for storing the balls.
* For taking 1 ball at a time 
  paddle wheels with dc geared 
  motor is used.
* For launching the ball blower 
  mechanism is used.


 ### DESIGN 4

![img_20180909_120854](https://user-images.githubusercontent.com/42380787/45262799-b060bc80-b43b-11e8-83de-fda14c54df2a.jpg)


* For moving the toy traked wheels 
  are used
* The balls are stored in a 
 cuboidal box.
* For accepting the ball Slider CAM 
  Mechanism is used.
* For taking 1 ball at a time 
  paddle wheel mechanism is used.
* For launching the ball wheel 
  roller mechanism is used



* ## PUGH CHART

OBJECTIVE|DESIGN IDEA 1| DESIGN IDEA 2| DESIGN IDEA 3| DESIGN IDEA 4 |
---------|----------------|-----------|--------------|---------------|
Safety |-|+|+|Datum|
Portability|++|--|-|Datum|
Battery sizing|+|++|++|Datum|
Aesthetics|-|++|++|Datum|
(+ve )|19|26|26|0|
( -ve )|13|14|7|0|
Total|6|12|19|0|

* ## JUSTIFICATION 

### Safety

|Design number|Score|Justification|
|-------------|-----|-------------|
|Design 1|-| Because of presence of two foam wheels, the impact will be more and hence not safe|
|Design 2|+| Because of presence of spring, the total impact on the ball will be more|
|Design 3|+| There is presence of blower. it will be having its own protection and also the tank will cover it, so there is less or no chance that it causes damage.|

### Portability

|Design number|Score|Justification|
|-------------|-----|-------------|
|Design 1|++| The storage box is attached to the system. Hence the size of the toy will become smaller.|
|Design 2|--| Because of presence of hexapod the chasis should be strong enough hence usually made of steel. And also      helical storage adds the weight.|
|Design 3|-| Due to the presence of blower it will it will be heavier.|


### Battery size

|Design number|Score|Justification|
|-------------|-----|-------------|
|Design 1|+| The battery needed is 4.5 AH of 12v (that of datum is 5.4 AH of 12v)|
|Design 2|++| The battery needed is 3.6 AH of 12v.|
|esign 3|++|The battery needed is 3.6 AH pf 12v.|  


### Aesthetics

|Design number|Score|Justification|
|-------------|-----|-------------|
|Design 1|-| As complex structures looks more attractive for children of age 10-14 years,so conveyor belt is better.|
|Design 2|++| Hexapod is more attractive towards child than wheels.|
|Design 3|++| C shaped wheels looks more attractive for child.|

* ## CLUSTERING OF SUB SYSTEM


![screenshot 20](https://user-images.githubusercontent.com/42494834/45549039-f951b000-b843-11e8-86a2-3e8665c76453.png)


## SUB SYSTEMS LIST

1)Joystick unit                                                                                                            
2)Launching  unit                                                                                                  
3)Power supply unit                                                                                                     
4)Locomotary Unit                                                                                                      



## INTERACTIONS BETWEEN THE SUBSYSTEMS


### 1) JOYSTICK UNIT


|JOYSTICK UNIT|  |LAUNCHING UNIT|POWER SUPPLY UNIT |LOCOMOTORY UNIT|
|------------|--|--------------|------------------|---------------|
| | MATERIAL |0|0|0|
| |DATA|1|1|1|
| |ENERGY|0|0|0|
| |SPATIAL ARRANGEMENT|0|0|0|

### JUSTIFICATION

JOYSTICK UNIT to POWER SUPPLY UNIT (DATA) – Data transfer take place between joystick unit and power supply unit  when the joy stick unit is commands to do so.

JOYSTICK UNIT to LOCOMOTARY UNIT (DATA) – Data transfer take place between joystick unit and locomotory  unit  when the joy stick unit is commands to move.

JOYSTICK UNIT TO LAUNCHING UNIT (DATA) -  Data transfer take place between joystick unit and launching  unit  when the joy stick unit is commands to launch.

### 2) LAUNCHING UNIT 

|LAUNCHING UNIT| |JOYSTICK UNIT| POWER SUPPLY UNIT| LOCOMOTARY UNIT|
|--------------|-|---------------|------------------|----------------|
| |MATERIAL|0|0|0|
| |DATA|1|0|0|
| |ENERGY|0|1|1|
| |SPATIAL ARRANGEMENT|0|1|1|

### JUSTIFICATION

LAUNCHING UNIT TO JOYSTICK UNIT (DATA) - Joystick commands the launching unit to launch. Hence there is data floow.

LAUNCHING UNIT TO POWER SUPPLY UNIT (ENERGY) - Launching unit draws power (energy) from the power supply unit to launch.

LAUNCHING UNIT TO POWER SUPPLY UNIT (SPATIAL) - Power supply unit and the launching unit are fixed besides.

LAUNCHING UNIT TO LOCOMOTARY UNIT (SPATIAL) - Locomotary unit and the launching unit are fixed besides.


### 3) POWER SUPPLY UNIT

|POWER SUPPLY|   |LAUNCHING UNIT| JOYSTICK UNIT| LOCOMOTARY UNIT|
|------------|---|--------------|--------------|----------------|
| |MATERIAL|0|0|0|
| |DATA|0|1|0|
| |ENERGY|1|0|1|
| |SPATIAL ARRANGEMENT|0|0|0|

### JUSTIFICATION

POWER SUPPLY UNIT TO JOYSTICK UNIT (DATA) - Command the system to move and launch the balls is done by joystick using the 
                                            power supply.

POWER SUPPLY UNIT TO LAUNCHING UNIT(ENERGY) - Power supply unit supplies the power to the launching unit to launch the TT 
                                              balls.

POWER SUPPLY TO LOCOMOTARY UNIT(ENERGY) - The power supply unit supplies the power to the locomotary unit to move the toy.


### 4) LOCOMOTARY UNIT


|LOCOMOTARY UNIT|   |LAUNCHING UNIT| JOYSTICK UNIT| POWER SUPPLY UNIT|
|---------------|---|--------------|---------------|-----------------|
| |MATERIAL|0|0|0|
| |DATA|0|1|0|
| |ENERGY|0|0|1|
| |SPATIAL ARRANGEMENT|1|0|1|


### JUSTIFICATION

LOCOMOTARY UNIT TO JOYSTICK UNIT(DATA) - Command the system to move by joystick.

LOCOMOTARY TO POWER SUPPLY UNIT (ENERGY) - Power supply unit supplies power to locomotary unit for moving.

LOCOMOTARY UNIT TO LAUNCHING UNIT (SPATIAL ARRANGEMENT) - As launching unit is placed above the locomotary unit.

LOCOMOTARY UNIT TO POWER SUPPLY UNIT(SPATIAL ARRANGEMENT) - As power supply unit(battery) is placed in the system.


                                        

