# Conceptual Design

# problem defination:
### To design a loading and unloading machine which loads and unloads light weighted materials.The machine should be flawless,strong,durable,movable,quick enough and should have good strength and capacity.Mainly it should be semi-automatic and power efficient.The machine to be delivered within 1 month.Accordingly,the machine should be able load and unload about 500-600 grams of weight. The budget constraint is about 5000-6000 INR and the size of the machine should be about 2 ft in length,1 ft in breadth and 3 ft in height.The machine should be controlled by remote this will be my mode of instructions and it should also have speed adjustments.It should lift about 1-2 materials at a time and should have extra space to store necessary things.The machine should also comprises of weight limit indicator and should provide acknowledgement once the work is done .As some additional feature the machine should comprise of few brushes and soft sponges at the base of the machine to clean the floor.
#  inputs and outputs:

 |SL No.| Inputs | Outputs |
 |------|--------|---------|
 |1.|Electrical Energy|Mechanical Energy|
 |2.|Materials,items to be loaded|materials to be unloaded|
 |3.|Display speed adjustments|Acknowledgement|

# black box model:

![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/bb.png?raw=true)

#  list of Functions :
###  1.Input of electrical energy
###  2.Recieving the starting commands given through remote 
###  3.Identify and process the commands given. 
###  4.Display the speed adjustments
###  5.Process the above comanda 
###  6.load the items or materials required(output-meachanical energy) 
###  7.unload the items or materials required(output- mechanical energy) 
###  8.Acknowledgement

# Function tree:
       
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/tree%20(2).PNG)

# Glass box representation:


# Morphological chart:
|function|mean1|mean2|mean3|mean4|
|--|--|--|--|--|
|1.Lifting |u-shapped gipper|forklifts|electromagnetic cranes|robotic arm|
|2.mode of instructions|remote control|control rods(like potentiometer)|buttons|via aurdino|
|3.sensing|ultrasonic sensor|IR sensor|passive infrared sensor|pressure sensor|
|4.Medium of mobility|wheels|tangent arms|catepillar wheels|rollers|

1.
 ![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG-20190918-WA0048.jpg)
2.
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/robotic%20arm.jpg)
3.
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/robotic%20arm.jpg)




