We are using Arduino Uno as a main microcontroller. Firstly we need to interface Arduino which requires Arduino IDE to be installed and configured. The program written inside this IDE is usually referred to sketch.
Steps:
1.	Firstly all the required software were downloaded and installed.
2.	All the hardware together which involves connection of temperature, humidity and humidity sensor along with Xbee and LCD with Arduino was interfaced.
3.	Then, the interfacing code was written in arduino IDE. Here all the required library was downloaded and attached. And the value read from the different sensors were displayed in serial Monitor as well as LCD
4.	in serial Monitor as well as LCD Then by using XCTU software communication was done between router Xbee and co-coordinator Xbee.

So let's now check if the ZigBee network is working properly. Let's plug the shield with the router Xbee on the Arduino board, check the RHT03 connections (its pin 2 now goes through pin 7 in the shield) and power on the Arduino. Then plug the coordinator Xbee via Explorer to the PC and start XCTU, select serial port, read the modem and go to Terminal tab to see the readings that should appear:
Here Xbee also sends data to the host computer through GUI where we have our GUI that is made using Java Swing.