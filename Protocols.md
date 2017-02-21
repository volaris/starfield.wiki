# Remote Controller <-> Control Server
This is not yet fully implemented.  
The [Open Sound Control](http://opensoundcontrol.org/) Protocol is used to configure the control server. The configuration of the server and currently running and available animations can be enumerated using the [OSC Query](https://github.com/mrRay/OSCQueryProposal) protocol.

# Control Server -> Display Drivers
The control server sends pixel data to the display drivers using the [Open Pixel Control](http://openpixelcontrol.org/) protocol.  
This is the pixel layout in the OPC stream:  
`[(X0, Y0, Z0) … (X0, YN, Z0), (X0, Y0, Z1) … (X0, YN, Z1) … (X0, YN, ZN), (X1, Y0, Z0) … (XN, YN, ZN)]`

# Remote Kinect Controllers -> Control Server
The protocol the remote Kinect control computers use to send Kinect data to the control server is not yet defined.

# Display Drivers -> Fadecandy
After the display drivers receive the pixel data from the OPC stream, they send it to the attached Fadecandy over a USB data protocol.

# Fadecandy -> WS2812B
The protocol the Fadecandy uses to drive the [WS2812B](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf) LEDs is a one wire serial protocol.