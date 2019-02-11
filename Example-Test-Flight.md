# Using the Control 
* Put the aircraft into a Flight Mode where the controller can:
    * use a toggle switch to Arm the aircraft
    * use a toggle switch to activate [Takeoff Mode](https://docs.px4.io/en/flight_modes/takeoff.html) and hover to a known altitude (indoor = 9 - 11ft: outdoor = ''TBD'')
    * use a toggle switch to activate [Landing Mode](https://docs.px4.io/en/flight_modes/land.html) (unassisted)
    * use a toggle switch to activate a Failsafe mode
## Objectives
* see the aircraft takeoff and land  
* get familiar with programming the Handcontroller - safety backup
* have a safe mechanism to land the aircraft outside the PC
# Using the Ground Control Station (GCS)
* Repeat the above using QGroundControl
* Increase the rate at which the aircraft will takeoff and land 
## Objectives
* Have a easy way to test GCS radio with aircraft
* test the limits of the speed controller for vertical flight
# Simple Orbit
* Using the GCS...
    * have the vehicle takeoff to a known altitude (above)
    * use a toggle switch to do a simple orbit clockwise and return to position
    * use a toggle switch to do a simple orbit counter-clockwise orbit and return to position
    * have the vehicle active Landing Mode (above)
        * in this case the vehicle will land immediately where it is.  later we'll active modes where the Landing Aid is used to guide the aircraft back to a home position
## Objective
* have a simple way to test the flight capability of the aircraft
* have a way to orbit the pattern to eventually have the landing pattern in different areas of the screen

