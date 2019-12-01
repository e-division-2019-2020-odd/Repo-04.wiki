## BUILDING PHASE:

### **a.SUBSYSTEM NAME: BASE[Function-Movement]**

### **b.FABRICATION PLAN:**

The fabrication plan of sprint-1 i.e; a base that performs a function of movement.It involves that usage of 4 dc motors that are controlled by two 2-channel relay with 12V input that is integrated with arduino mega 2560.

### **c.INTERACTION ASPECT DETAILS:**


|INPUT|SUBSYSTEM-2|
|--|--|
|material|1   | 
|data|  0  | 
|energy|  1 | 

### Justification:

1.Material to load is given by user input system to loading and unloading system.

2.No data is transferred to the system.

3.Energy is required for the subsystem.
 

### **d.BUILT SUBSYSTEM IMAGE:**
![](https://github.com/e-division-2019-2020-odd/Repo-04/blob/master/IMG-20191114-WA0029.jpg)

### **e.PROGRAM:**

{pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

  Serial.begin(11500);

}

void loop() {
   
  {
    digitalWrite(11,HIGH);

    digitalWrite(12,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(5,HIGH);

    delay(500);

    digitalWrite(11,LOW);

    digitalWrite(12,LOW);

    digitalWrite(6,HIGH);

    digitalWrite(5,HIGH);

    delay(500);

    digitalWrite(11,HIGH);

    digitalWrite(12,HIGH);

    digitalWrite(6,LOW);

    digitalWrite(5,LOW);

    delay(500);
   
  }

 }

