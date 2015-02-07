Objective: pick up a trash can and move the robot with the can into the autonomous landfill area without going into the landfill itself (penalty??)

* The robot will be able to lift the recycle container or the tote with the same arm and the same autonomous program. The drive team will determine which to lift based on our alliance partners' capabilities. We want to deliver the same item (either tote or recycle container as our alliance partners)
* We would like a selector switch to select between a program that turns CW, CCW, and NO AUTO MODE. See below for the description of the turns.
* Drive team will position the bot next to the recycle container or tote as its initial position, with the arm in the correct position to pick it up.
* Initialize robot.
  * reset encoders
  * reset gyro
  * initialize PID
  * set drive speed
  * PID is engaged
  * stop after X rotations as specified by the encoders
* Zero the height of the lifter against lower limit switch
* Raise the lifter to engage with the recycle container or tote and continue to lift to a lifer height of 24 inches from the floor (measured from the bottom of the bearing block to the floor). This will acommodate either the tote or the recycle container and get either over the step.
* Drive the robot in reverse in a straight line 100 inches,
  * reset encoders
  * reset gyro
  * initialize PID
  * set drive speed - ramp up the speed and ramp down to prevent the can from falling
  * PID is engaged
  * stop after X rotations as specified by the encoders
* Rotate 90 degrees.
  * Direction of rotation is based on the location we start at. We will want a selector switch to select between CCw turn and CW turn.
  * CCW if we start on the left side of the field  (as seen from drive station)
  * CW turn if we start on the right side of the filed (as seen from drive station)
  * If we start in the center, turn either way, or decide based on what our alliances are doing.
  * The reason for differnt turning directions is to position the arm and tote we are carrying away from the other alliance members so that they don't damage us.
* We do not need to place the can on the floor for it to score points. This is optional. 
* Stop and hold position.