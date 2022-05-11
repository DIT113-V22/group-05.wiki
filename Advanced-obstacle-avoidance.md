## Summary
The emulated car will automatically avoid obstacles appearing on the current path while keeping as close as possible to the set route towards the target Destination. It will also avoid incoming objects from inside.
## Functional requirements
- if the car is moving forward when obstacle starts coming towards the car front it will move backwards then swerve right or left to move out of the obstacles way if it continues to come towards the car.
- If the car is moving for when an obstacle starts coming towards the car back it will move forward then swerve right or left to move out of the obstacle way if it continues to come towards the car.
- If an obstacle comes towards the cars besides it will make a quick movement to move the position of the car out of the way of the object that is coming towards it
- if the car is stopped from going great spree to zero speed it will be registered as a big collision.
- If the car angle is changed greatly in under a second it will register as a big collision
## Non-functional requirements
- after the car has made a swerve right or left to avoid an object the angle of the car will return back to moving forward or backwards exactly depending on if the car avoided going backwards or going forwards.
- If an incoming obstacle comes towards the side of the car the car will keep on moving to avoid that obstacle when it no longer registers the obstacle by the sensor the car will continue to move or a second or two to ensure it has avoided the obstacle.
- The car will be able to register if it's in a big collision
## Issues connected with this milestone
[Advanced Obstacle Avoidance Issues](https://github.com/DIT113-V22/group-05/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Advanced+obstacle+avoidance%22)