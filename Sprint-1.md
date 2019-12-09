## Sprint 1 building phase

**Subsystem 1**

**Folding mechanism**

** program **
void setup()
{
pinMode(6,OUTPUT);
pinMode(7,OUTPUT);
}

void loop()
{

digitalWrite(6,LOW);
digitalWrite(7,HIGH);
delay(620);
digitalWrite(6,HIGH);
digitalWrite(7,HIGH);
delay(620);
digitalWrite(6,HIGH);
digitalWrite(7,LOW);
delay(620);
digitalWrite(6,HIGH);
digitalWrite(7,HIGH);
delay(620);
}



