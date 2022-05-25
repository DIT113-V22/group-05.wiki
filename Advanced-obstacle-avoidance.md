## Summary
The car will automatically avoid obstacles appearing on the current path while keeping as close as possible to the set route towards the target Destination. It will also avoid incoming objects from inside.
## Functional requirements
- The car shall be able to move backwards automatically and swerve either left or right when an object is coming towards the car. 
- The system shall be able to register obstacles within 23 centimeters using the ultrasonic sensors.
- when the car angle is changed greatly in under a second it will register as a big collision
- The system will be able to register a collision when it occurs.
## Non-functional requirements
- after the car has made a swerve right or left to avoid an object the angle of the car will return back to moving forward or backwards exactly depending on if the car avoided going backwards or going forwards.
- The car shall respond to incoming moving objects by moving out of the way within 1 second.
- when an incoming obstacle comes towards the side of the car the car will keep on moving to avoid that obstacle when it no longer registers the obstacle by the sensor the car will continue to move for a second or two to ensure it has avoided the obstacle.
## Issues connected with this milestone
[Advanced Obstacle Avoidance Issues](https://github.com/DIT113-V22/group-05/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Advanced+obstacle+avoidance%22)