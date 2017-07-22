Crowtail- Thumb Joystick is a Crowtail compatible module which is very similar to the 'analog'joystick on PS2 (Playstation 2) controllers. Two direction movements will output different analog signals as they are actually two potentiometers. The resistor is -10k for each.The joystick also has a push button that is could be used for special applications. When the module is in working mode it will output two analog values representing two direction. The value is restricted in a little small range(e.g 200~700)compared to the normal joystick, while it is around 1023 when the button is pushed, so that the MCU can detect the action of pressing.

![](https://www.elecrow.com/wiki/images/thumb/7/7d/Crowtail-_Thumb_Joystick.JPG/400px-Crowtail-_Thumb_Joystick.JPG)

Features:

5V/3.3V Compatible
Analog Output

Application:

Robot remot

Game Controller

Specifications:

Item	Min	Typical	Max	Unit

Working Voltage	4.75	5.0	5.25	V

Output Analog Value （X coordinate）	200	516	800	/

Output Analog Value （Y coordinate）	200	516	800	/

Usage:

The Crowtail-Thumb Joystick is an analog device that outputs analog signal from 0 to 1023. That requires us to use the analog port of Arduino to take the readings.

1.Connect the module to the A5/A4 of Crowtail-Basic Shield using the 4-pin Crowtail cable.

2.Plug the Crowtail- Basic Shield into Arduino or Crowduino.

3.Connect Arduino or Crowduino to PC by using a USB cable.

![](https://www.elecrow.com/wiki/images/thumb/2/2a/IMG_2776.JPG/800px-IMG_2776.JPG)

4.Copy and paste code below to a new Arduino sketch, opload.

/*
 Thumb Joystick demo v1.0
 connect the module to A4&A5 for using;
*/

 void setup() {
 Serial.begin(9600);
}

void loop() {
 int sensorValue1 = analogRead(A5);
 int sensorValue2 = analogRead(A4);
 Serial.print("The X and Y coordinate is:");
 Serial.print(sensorValue1, DEC);
 Serial.print(",");
 Serial.println(sensorValue2, DEC);
 Serial.println(" ");
 delay(200);
}

5.You can check the values of the output analog signals by opening the Serial Monitor.

![](https://www.elecrow.com/wiki/images/1/1f/Joystick_result.png)




