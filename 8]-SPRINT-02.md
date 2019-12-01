## BUILDING PHASE:

### **a.SUBSYSTEM NAME: FORKS[Function-Loading and Unloading]**

### **b.FABRICATION PLAN:**

The fabrication plan of sprint 2 i.e;forks that performs the function of loading and unloading objects.It involves the usage of a dc motor to which a pinion is attached and along the fork mechanism rack is attached and controlled by a 2-channel relay thus,using rack and pinion mechanism the forks go up and down and perform loading and unloading with a 12V input that integrated with arduino mega 2560. 

### **c.INTERACTION ASPECT DETAILS:**

|INPUT|SUBSYSTEM-1|
|--|--|
|material| 0|
|data|  0| 
|energy| 0 |

### Justification:

1.No material is going to the subsystem.

2.NO data is given to user input subsystem.

3.No energy is sent to user input subsystem.



### **d.BUILT SUBSYSTEM IMAGE:**
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG-20191116-WA0002.jpg) ![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG-20191120-WA0034.jpg)

### **e.PROGRAM:**
void setup() {
  
   pinMode(2,OUTPUT);

  pinMode(3,OUTPUT);

  Serial.begin(9600);



}

void loop() {

{
    digitalWrite(2,HIGH);

    digitalWrite(3,LOW);

    delay(800);
}

{
    digitalWrite(2,LOW);

    digitalWrite(3,HIGH);

    delay(800);
  }

}         


