Welcome to the ArduBoardControler wiki!

On the following sites I want to give you all information needed to equip you VESC bldc Controller with the ArduBoardControler.

![](https://raw.githubusercontent.com/RollingGecko/ArduBoardControler/gh-pages/images/Pictures/ReadyTX.jpg)


#But what is the ArduBoardControler?

Arduino based remote for VESC with nRF24

Library https://github.com/RollingGecko/VescUartControl required

To the VESC is a message send with joystick information and buttons pressed. VESC handels the message like a message needed for the nunchuk app. For deltails to the nunchuk app on the vesc please refer to:

http://vedder.se/2015/01/vesc-open-source-esc/

The firmware of the VESC must be adapted, so that the UART message can be handled. Pull request is following soon. So far use please my fork:

https://github.com/RollingGecko/bldc.git

#Specification
* Remote to VESC over nRF24 Radio
* Reading of X/Y joystick positions and 2 buttons and transmit to vesc
* Vesc is connected over UART to remote Ardunio nano
* All measured values from VESC like input voltage, current etc. is send to remote
* TX is master and RX slave: Sending direction  nRF24 from TX to RX. Feedback only over acknowledgement message

#Forum
For discussions etc. refer to the [forum](https://endless-sphere.com/forums/viewtopic.php?f=35&t=73812).

