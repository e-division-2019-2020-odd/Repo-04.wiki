# Conceptual Design

## Problem Definition:
### To design a loading and unloading machine which loads and unloads light weighted materials.The machine should be flawless,strong,durable,movable,quick enough and should have good strength and capacity.Mainly it should be semi-automatic and power efficient.The machine to be delivered within 1 month.Accordingly,the machine should be able load and unload about 500-600 grams of weight. The budget constraint is about 5000-6000 INR and the size of the machine should be about 2 ft in length,1 ft in breadth and 3 ft in height.The machine should be controlled by remote this will be my mode of instructions and it should also have speed adjustments.It should lift about 1-2 materials at a time and should have extra space to store necessary things.The machine should also comprises of weight limit indicator and should provide acknowledgement once the work is done .As some additional feature the machine should comprise of few brushes and soft sponges at the base of the machine to clean the floor.

##  Inputs and Outputs:

 |SL No.| Inputs | Outputs |
 |------|--------|---------|
 |1.|Electrical Energy|Mechanical Energy|
 |2.|Materials,items to be loaded|materials to be unloaded|
 |3.|Display speed adjustments|Acknowledgement|

##  Black box model:

![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/bb.png?raw=true)

## List of Functions.

### 1.Input of electrical energy
###  2.Controlling the machine via remote.
###  3.Receives and process the commands given. 
###  4.The machine starts moving. 
###  5.Instructions are given to lift the load.
###  6.Commands are processed by the machine.
###  7.Machine loads the items or materials required(output-mechanical energy)    
###  8.Commands are given to unload the material.  
###  9.Machine processes the command given.  
###  10.Machine unloads the items or materials required(output- mechanical energy)
###  11.Acknowledgement

##  Function tree:
       
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/4%20(2).PNG)

## MAIN FUNCTIONS: 

###  1.Receiving and processes the commands.

###  2.Loading the materials.

###  3.Unloading the materials

## User and system interaction

||**Receiving and Processing commands**||
|-|---------------------------------|-|
|S.no.|User action|System behavior||
|1.|Give input (electric energy)i.e; on the switch||
|2.||Machine turn ON's|
|3.|Commands are given to move ahead||
|4.||Above command is received and processed|
|5.||Machine starts moving|
|6..|Commands are given to load the materials ||
|  |**Loading the materials**||
|7.|Start loading materials & items|  |	
|8.|  |Check the weight and size of material or items|
|9.|  |If appropriate machines starts loading|  |
|10.|  |If not, rejects with red light indication|
|11.|User changes load|  |	
|  |**Unloading the materials**||
|12.|Give command via remote|  |	
|13.|  |Receives & processes the choice|
|14.|User takes the load to the destination & gives command to unload & turn off via remote|  |	|
|15.||Machine receives & processes the command| 
|16.||Machine unloads the load at required place|  
|17.||Machine turns off|


##  Glass box representation:
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/gb%206.jpg?raw=true)

##  Morphological chart:
|Function|Mean1|Mean2|Mean3|Mean4|
|--|--|--|--|--|
|1.Lifting |u-shapped gipper ![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/1.jpg)|forklifts![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/3.png)|electromagnetic cranes![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/3.jpg)|robotic arm![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/2.jpg)|
|2.mode of communication|Bluetooth module ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS1hJq5H2B9etxizrMtuu-hbh1Pkmz04nL1c_qkaV5gYYAQPYvC) |Joysticks module ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR-W--H9EEM8A81DoMd0DZyGX2SgB1Yi0_VaV2WFMh6ryzKPH2FGw) |remote ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSWcYTw1kNhHxbaWE6DItY_Z8P3D36-DdgCVlhd8erS4vrjytYslA)|app control ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQxEGXdP9b0bM5yX-XP5PwWHo9bz3XjgCsJIgTCaHKrDDpjaepv)|
|3.sensing|ultrasonic sensor![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/9%20-%20Copy.jpg)|IR senor![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/9%20-%20Copy.png)|passive infrared sensor![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/11%20-%20Copy.jpg)|pressure sensor![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/12.jpg)|
|4.Medium of mobility|wheels![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/13.jpg)|tangent arms![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/14.jpg)|catepillar wheels![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/15.jpg)|rollers![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/16.jpg)|
|5.Acknowledgement|Buzzer ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRywKzzzFsDP7TPEZ3ARy1WvqKc-gSb05K_rd3UEeoufsR0-U_TAw)|beep sound ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStxKfBZg5hMOywPiY58u4b2kpI_HX6GrCcA-9Eqn4hTbhLkFXgnQ)|LED ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT-sSvu4uZYnMaQiwY8_GJTK3SdIxs5aq31vEMIamOM6upsDV4Dcw) |Vibration ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSDB-mANjwJuBbc835H4sBXBVkn2MlaxT1FnL3iLKREJPI_lLy2)|

## DESIGN 1.
 ![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG-20190918-WA0048.jpg)


* This is a electromagnetic crane.
* It consists of a magnetized electromagnet to hold objects.
* The disadvantage of this machine is it can only metallic objects.
* AS usual this works on dc motors and servo motors also it consists of arms.
* It consists of a 12V battery.


## DESIGN 2.
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG_20191008_215506.jpg)

*This is a forklift with gear mechanism.
* It includes worm and worm wheel.
* It involves a mechanism in which rotatory motion is converted to linear motion.
* It has bent ends at the end so that the object is held properly.

## DESIGN 3.
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/forklift.jpg)

* This is a forklift with chain mechanism.
* It consists of tough wheels with patterns for friction for locomotion.
* It has bent ends at the end so that the object is held properly.
* AS usual this works on dc motors and servo motors.

## DESIGN 4.
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/22222.jpg?raw=true)

* This is a electromagnetic crane.
* It consists of a magnetized electromagnet to hold objects.
* The disadvantage of this machine is it can only metallic objects.
* AS usual this works on dc motors and servo motors also it consists of arms.
* It consists of a 12V battery.





