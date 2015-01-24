## Focus areas
- use the Button class instead of getraw button methods
- review shaft encoder reset, ratings, values
- study WPIlib PID controller code
- design PID w/encoders & gyro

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