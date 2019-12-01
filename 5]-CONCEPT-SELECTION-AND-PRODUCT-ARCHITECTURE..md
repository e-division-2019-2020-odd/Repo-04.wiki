## Identified and prioritized objectives:
### 1.Power efficient.
### 2.Durable and strong.
### 3.Quick enough.
### 4.Mobility.

## Assigning Weightage for stated objectives

|**Objectives**|**Weightage**|
|---------|----------|
|1.Power efficient|09|
|2.Durable and strong|09|
|3.Quick enough|08|
|4.Mobility|07|

## PUGH CHART
|Objections|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|Weightage|
|----------|------------|--------------|-------------|-------------|---------|
|Power efficient|Datum|-|+|--|09|
|Durable and strong|Datum|+|++|-|09|
|Quick enough|Datum|+|-|+|08|
|Mobility|Datum|--|+|-|07|
|+ Score|0|17|34|8||
|- Score|0|-23|-8|-34||
|Total|0|-6|26|-26||
The Best conceptual design is:______________

## Justification of PUGH chart
|design idea no.s|objective|score given|justification|
|--|--|--|--|
|1.|power efficient|datum|-|
|   |durability|datum|-|
|   |quick enough|datum|-|
|   |mobility|datum|-|
|2.|power efficient|-|it has many robots at the base and elbows so it requires more power|
|  |durable and strong|+|it has strong wheels and many connected arms so it is durable|
|  |quick enough|+|it is quick enough as it has light weight wheels|
|  | mobility|--|its mobility is slow |
|3.|power efficient|+|it is power efficient because it has electromagnetic force which needs less power|
|  |durable and strong|++|it is very durable and strong as magnetic power has long life|
|  |quick enough|-|the machine is heavy compared to other designs|
|  |mobility|+|its mobility is good as it runs on mini wheels|
| 4. |power efficient|--|as it has complex body it needs more power|
|  |durable and strong|-|it is less durable because there are chances of faliure of front loading part(due to chain mechanism)|
|  |quick enough|+|it is quick enough|
|  |mobility|-|its mobility is slow as it is complex compared to other designs|
 
## Selected design:
![](https://github.com/e-division-2019-2020-odd/Repo-04/raw/master/IMG_20191008_215506.jpg)
## Clustering of subsystems:
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/Capture%202.PNG?raw=true)









## Identified list of subsystems:

1.Input unit.

2.Loading unit.

3.Unloading unit.

4.Acknowledgement.

## Component Hierarchy:
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/HKGUG%20(3).PNG)

##  System Interaction details tables:

###  1. User input system.

|INPUT|LOADING AND UNLOADING SYSTEM|NOTIFICATIONS SYSTEM|
|--|--|--|
|material|1   | 0   |
|data|  0  |  0 |
|energy|  1 |  1 |

### Justification:

1.Material to load is given by user input system to loading and unloading system and no material is going to notification system.

2.No data is transferred to both the systems.

3.Energy is required for both the subsystems.
 
###  2.Loading and Unloading system.

|INPUT|USER INPUT SYSTEM|NOTIFICATION SYSTEM|
|--|--|--|
|material| 0|  0|
|data|  0|  1|
|energy| 0 | 1|

### Justification:

1.No material is going to both the subsystems.

2.NO data is given to user input subsystem whereas data is transferred to notification system i.e;information is sent.

3.No energy is sent to user input subsystem whereas notification subsystem needs energy for indication.

###  3.Notification system.

|INPUT|USER INPUT SYSTEM|LOADING AND UNLOADING SYSTEM|
|--|--|--|
|material|  0|  1|
|data| 1 |  0|
|energy| 0 |  1|

### Justification:

1.NO material is going to user input system whereas after loading material is transferred  is going to loading and unloading subsystem.

2.Data is transferred from notification system to user input subsystem but not to loading and unloading system.

3.NO energy is transferred from notification subsystem to user input subsystem whereas energy is required to notify after loading and unloading is done.
