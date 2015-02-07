Objective: pick up a trash can and move the robot with the can into the autonomous landfill area without going into the landfill itself (penalty??)

* Drive straight to the can (we may position the bot next to the can as its initial position)
  * reset encoders
  * reset gyro
  * initialize PID
  * set drive speed
  * PID is engaged
  * stop after X rotations as specified by the encoders
* Determine the height of the lifter
* Determine the current position of the arm
* Move the arm into a detent position at zero degrees
* Raise the arm quickly to a position below the outer edge of the can
* Raise the arm slowly to engage with the can and continue to lift
  * how far do we need to lift the can? How does the step it must cross matter in terms of height?
* Drive the robot forward in a straight line a specified distance
  * reset encoders
  * reset gyro
  * initialize PID
  * set drive speed - ramp up the speed and ramp down to prevent the can from falling
  * PID is engaged
  * stop after X rotations as specified by the encoders
* place the can on the floor (is this worth any points?)
  * bring the arm down
  * swing the arm out of the way
  * drive the robot backwards
