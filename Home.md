Welcome to the ArduBoardControler wiki!

On the following sites I want to give you all information needed to equip you VESC bldc Controller with the ArduBoardControler.

#But what is the ArduBoardControler?

The ArduBoardControler is a remote device with full telemetry to control the VESC bldc Controller that allows use the so called Nunchuk app on the VESC as well as normal current control.

##Specification overview
*     Remote to VESC over nRF24 Radio
*     Reading of X/Y joystick positions and 2 buttons and transmit to vesc
*     Vesc is connected over UART to remote Ardunio nano
*     All measured values from VESC like input voltage, current etc. is send to remote
*     TX is master and RX slave: Sending direction nRF24 from TX to RX. Feedback only over acknowledgement message


