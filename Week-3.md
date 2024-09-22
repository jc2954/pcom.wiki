# Reading

## The DESIGN of EVERYDAY THINGS
by Don Norman

Two of the most important characteristics of good design are: **Discoverability** and **Understanding**. With complex devices, discoverability and understanding require the aid of manuals or personal instruction. **In the best case**, the products should also be delightful and enjoyable - aesthetic of form and quality of interaction.

Discoverability: Is it possible to figure out how to perform it. Discoverability results from appropriate application of five fundamental psychological concepts: affordances, signifiers, constraints, mappings, feedback and **Conceptual model of the system**

Understanding: How is the product supposed to e used. What does it mean

Industrial design: The professional service of creating and developing concepts and specifications that optimize the function, value and appearance of products and systems for the mutual benefit of both user and manufacturer

Interaction design: The focus is upon how people interact with technology. The goal is to enhance people's understanding of what can be done, what is happening and what occurred. This design draws upon principles of **psychology, design, art and emotion to ensure a positive, enjoyable experience**.

Experience design: The practice of designing products, processes, services, events and environments with a **focus placed on the quality and enjoyment of the total experience** 

Human-centered design: (beside logic and mechanism, human behavior was relevant to the design of technology) The process that ensures that the designs match the needs and capabilities of the people for whom they are intended 

Fundamental Principles of Interaction: 


## Resistor calculation:

it will just change the intensity that go through the diode.

so from :

330 ohm will give around 11 mA
220 ohm 17 mA
150 ohm 25 mA

the foramula is :

(Tension delivered - tension needed)/R = Intensity.

I use 5volts for delivered by arduino and 1,2 volts needed by Del. So : (5-1.2)/330 = 0,01151515


****Digital inputs:**** Sense physical world by Yes or No (off and on). If voltage is flowing, the circuit is on, If it is not flowing, the circuit is off. To make a digital circuit, you need a circuit, and a **movable conductor which can either complete the circuit or not **

https://itp.nyu.edu/physcomp/lessons/digital-input-output/ Figure 1 Shows:

The current has two directions. It can go to ground: through the resistor or through the microcontroller. When the switch is closed, the current will follow the path of least resistance - to the microcontroller pin and the microcontroller pin will then read as high voltage or HIGH. When the switch is open, the resistor connects the digital input to ground, so that it reads as zero voltage or LOW.

**Digital Output**: Allow you to control activities which can have two states. With a digital output, you can either turn something off or on.

Outputs, they produce very little current. the electrical signals that they read and write are mainly changes in voltage, not current. When you want to read an electrical change that is high-current, you limit the current input using a resistor.

**Analog Input**: An analog input to a microcontroller is an input that read a variable voltage that powers the microcontroller itself. Many transducers are available to convert various changing conditions of changing electrical quantities like photocells, Force-sensitive resistors
Photocells: convert the amount of light falling on them to a varying resistance.
Thermistors: change resistance in response to changing heat
Force-sensitive resistors: change resistance based on the changing force applied to the surface of the sensor

In order to read these changing resistances, you put them in a circuit and pass a current through them, so that you can see the changing voltage that results. There are few variations on this circuit - voltage divider (variable resistor -> input to microcontroller -> fixed resistor); or potentiometer (variable resistor with 3 connections. the center wiper connects to microcontroller)

Since a microcontroller's inputs can read only two values - 0 volts or the controller's supply voltage, an analog input pin needs an extra component to read this changing or analog voltage and convert it to a digital form. An analog-to-digital converter(ADC) is a device that does it. It reads a changing input voltage and convers it to a binary value, which a microcontroller can then store in memory.

The ADC in the Arduino can read the input voltage at a resolution of 10 bits. That is a range of 1024 points. The smallest change it can read is 3.3/1024 = 0.0029 volts. 

When ADC read using analogRead(pin) command, the microcontroller stores the result in memory. It takes an int type variable to store this, because a byte is not big enough to the 10 bits of an ADC reading. A byte can hold only 8 bit, or a range from 0 to 255.

use delay(1) after analogRead read one pin after another

**Analog Output** 

_PWM_

> void setup(){
> pinMode(9, OUTPUT)
> }
> void loop(){
> int onTime = analogRead(A0);
> digitalWrite(9,HEIGH);
> delayMicosecond(onTime);
> digitalWrite(9, LOW);
> delayMicorsecond(1023-onTime);
> }

instead calculate ourselves, we can use analogWrite(9, onTime/4); onTime/4 to make 0 to 255

# Question:

**1. Speaker not make any sound**



![IMG_9215](https://github.com/user-attachments/assets/ddb5d4e4-2cc5-48c7-b83f-9e8310496276)

2. digitalRead(pin) doesn't show if the speaker is functioning
> int buttonState = 0; 

> void setup() {
>   // put you Serial.begin(9600);  r setup code here, to run once:

>  Serial.begin(9600);  
>  pinMode(9,OUTPUT);
> }

> void loop() {
>   // put your main code here, to run repeatedly:
>  //int analogValue = analogRead(A0); // read the analog input
>   //Serial.println(analogValue);      // print it
>   buttonState =digitalRead(9);
>   Serial.println(buttonState);
>   int sensorReading = analogRead(A0);
>   float frequency = map(sensorReading, 200, 900, 100, 1000);
>   //tone(8, 440,1000);
>   //delay(1000);
>   tone(8, frequency, 10);
>   delay(10);
> }
