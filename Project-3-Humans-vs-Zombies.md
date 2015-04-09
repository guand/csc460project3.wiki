# Introduction
In the final project of CSC 460 we teamed up with 3 other groups to create a game of Humans vs. Zombies (HvZ). Each of the groups controlled an IRobot's Create2 robot using a common base station which managed the overall game state, and sent joystick controller input. Any autonomous functionality was the responsibility of each group created independently. 

The other groups we collaborated with are:

* [Simon Diemert](https://github.com/sdiemert/CSC460Project3) and [Scott Low](https://github.com/scottlow)
* [Paul Moon](https://github.com/paulmoon/) and [Jordan Yu](https://github.com/Stymphalian)
* [Justin Guze](https://github.com/jguze) and [Paul Hunter](https://github.com/paulhunter/)

Additional information can be found on each of their github wiki pages.

## 1.1 Game Overview

Humans vs. Zombies is a modified version of tag with 2 sides: humans and zombies. Humans win by surviving for a pre-determined time period, and zombies win when they have “infected” or turned every human into a zombie. Because of the small number of roomba’s we start with one zombie and three humans. The humans and zombie are chosen by the base station when the game is initialized.

In our game humans use the IR transmitters as “guns” which “stun” the zombies for a period of time. Zombies cannot be killed only stunned, however, each time a zombie is stunned the length of time they are stunned for increases. While stunned a zombie cannot move thus giving the human roomba time to move away.

Human players start with a “shield” which allows them to take one hit from a zombie without becoming infected. After a period of time the shield will refresh, but if hit again the human will turn into a zombie.

A common base station provides the controllers which drive the each team’s roomba, and some teams have also implemented autonomous functionality such as wall detection. The following video shows how the game works.

[![Team Roomba Video](http://img.youtube.com/vi/rHvumUfkcDA/0.jpg)](http://www.youtube.com/watch?v=rHvumUfkcDA)

## 1.2 Hardware
**Arduino 2560 Mega**

<img src="https://github.com/guand/csc460project3/blob/master/images/image31.png" height="200px" />

The roomba was controlled by the ATMega2560 which has a microcontroller running at 16MHz. The board has 54 pins with 15 that can be used for PWM. One LED connected to pin 13 was primarily used to flash RTOS errors at the user. Other features include 4 UARTs (serial ports), a USB port, a power jack, and a mechanical button that resets the board.

**Arduino Equipment**

<img src="https://github.com/guand/csc460project3/blob/master/images/image01.jpg" height="100px" />
<img src="https://github.com/guand/csc460project3/blob/master/images/image02.jpg" height="100px" />
<img src="https://github.com/guand/csc460project3/blob/master/images/image00.jpg" height="100px" />
<img src="https://github.com/guand/csc460project3/blob/master/images/image26.png" height="100px" />
<img src="https://github.com/guand/csc460project3/blob/master/images/image34.png" height="100px" />

* Joystick - used to control the roomba movement and activation of the IR transmitter
* IR Transmitter - transmits a 38 KHz modulating signal to IR receiver
* IR Receiver - receives the signals sent by the transmitter
* Breadboard Power Supply (YwRobot) - provided power to the breadboard
* nRF24L01+Module - a radio that sends and receives packets
* HC-06 Bluetooth - a bluetooth radio used to receive commands from the phone

**iRobot Roomba Create-2**

<img src="https://github.com/guand/csc460project3/blob/master/images/image14.png" height="360px" />

The iRobot Roomba Create-2 is the roomba we use in the lab for project 3. It has an Arduino microcontroller mounted on top of it so that we can use both radios to transmit and receive packets from our ATMega 2560 microcontroller/Samsung Galaxy Nexus to control the roomba using information from iRobot’s API. 

**Samsung Galaxy Nexus**

<img src="https://github.com/guand/csc460project3/blob/master/images/image06.jpg" height="360px" />

The Samsung Galaxy Nexus was used to connect to the bluetooth radio and send movement commands (velocity and rotation) to the roomba. An Android app was created which tracked the user’s finger on the screen and mapped the movement to the desired roomba movement.

## 1.3 Software

**Atmel Studio**

Atmel Studio v6.2 is an IDE powered by Visual Studio used for developing programs for ARM and AVR microcontrollers. It provides a framework for compiling to ATMega2560 as the libraries have definitions for all the ports/pins, cpu speed, etc. We have added C++ compiler and linker settings so we can use some of the Arduino functionality in our project.

<img src="https://github.com/guand/csc460project3/blob/master/images/image15.jpg" height="360px" />

**Arduino IDE**

The Arduino IDE v1.6.3 is a cross-platform java application which makes it easy to write and upload code to the ATMega2560, as well as any other Arduino board. 

Unfortunately, the IDE assumes your code wants to be called in a loop as fast as possible which is not possible in the RTOS we are using which requires control over the entire program, including main().

For these reasons, we switched to Atmel Studio instead.

<img src="https://github.com/guand/csc460project3/blob/master/images/image17.jpg" height="360px" />