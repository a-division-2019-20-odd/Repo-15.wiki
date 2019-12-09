## GLuing Mechanism

we have used 2 sets of rack and pinion and we have  attached the gluestick to that and created the gluing mechanisms 

**Program**
void setup() {
pinMode(2,OUTPUT);
pinMode(3,OUTPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);


}

void loop()
{
digitalWrite(2,LOW);
digitalWrite(3,HIGH);
delay(1660);
digitalWrite(2,HIGH);
digitalWrite(3,HIGH);
delay(1660);
digitalWrite(2,HIGH);
digitalWrite(3,LOW);
delay(1660);
digitalWrite(2,HIGH);

digitalWrite(3,HIGH);
delay(1660);



digitalWrite(4,LOW);
digitalWrite(5,HIGH);
delay(3200);
digitalWrite(4,HIGH);
digitalWrite(5,HIGH);
delay(3200);
digitalWrite(4,HIGH);
digitalWrite(5,LOW);
digitalWrite(4,LOW);
digitalWrite(5,LOW);
delay(3200);

}
![](https://github.com/a-division-2019-20-odd/Repo-15/blob/master/WhatsApp%20Image%202019-12-09%20at%2010.26.33%20AM.jpeg?raw=true)

![](https://github.com/a-division-2019-20-odd/Repo-15/blob/master/WhatsApp%20Image%202019-12-09%20at%2010.27.07%20AM.jpeg?raw=true)