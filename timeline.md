## Focus areas
- setup arduino as external i/o controller
- use the Button class instead of getraw button methods
- review shaft encoder reset, ratings, values
- study WPIlib PID controller code
- design PID w/encoders & gyro
- connect spike and prove out control

## Development Timeline
2015-01-23
- shaft encoders are wired, objects created, ratings read and displayed
- git integration setup
  - c:\Users\FRC812\workspace\FRC_2015

2015-01-20
- found out that the cypress i/o module is no longer supported
- selected Ardunio solution as a replacement. George is programming
- fixed timing problem with solenoid to button triggers.

2015-01-21
- gyro data retrieval
- output to the riolog console
- re-hooked up the compressor
- electrically connected the pneumatic solenoids to the solenoid break out box, ports 0 and 1
- changed the power output to the pneumatic solenoids from 12 to 24v via jumper
- enabled doublesolenoid object in code
- buttons 1 & 3 read and attached to solenoid forward & reverse
- reduced output frequency for gyro (currAngle - prevAngle > 0.01)
- github repository setup
- 2014 code checked into github

2015-01-17
- resolved mDNS problem indicated by an inability of the drivers station to connect to the robot

 In prior years the cRIO received a static IP address. In 2015 the RoboRIO, which replaces the cRIO, is located by using mDNS aka Bonjour aka ZeroConf.

 mDNS works by sending out a broadcast asking devices on the network to report back what they are and the interfaces they support. This is all fine and good and works well, mostly.

 mDNS does not work when you connect an Ethernet cable between the laptop and the DLink wireless device when DLink is in Bridge mode. This problem presents itself in the form of not being able to deploy code to the RoboRIO.

 There are two possible setups for the robot and they require that you change the DLink from Bridge to AP mode or the reverse.

  1. Laptop -> Ethernet -> DLink: Set the DLink switch on the back into AP 2.5GHz mode
  1. Laptop -> Ethernet -> Cisco router -> WiFi -> DLink: set switch to Bridge mode

 As long as the above conventions are followed, the laptop should be able to communicate with the RoboRIO.

 The above information comes from ~90 minutes of debugging. Beware and be happy!

