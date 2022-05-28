## Summary
The car will automatically avoid obstacles appearing on the current path while keeping as close as possible to the set route towards the target Destination. It will also avoid incoming objects from inside.

*Use cas scenario for this milestone:*

As a user I want to be safe regardless of situation, and know the car can handle any possible accident and keep me safe if i cannot.
## Functional requirements
- The car shall be able to move backwards automatically and swerve either left or right when an object is coming towards the car. 
- The system shall be able to register obstacles within 23 centimeters using the ultrasonic sensors.
- The system shall register a crash when the car is in motion and makes a angle of change that is above 55° or below 55°
- The system shall register a crash if the car is stationary but the angle of the car is changed more than 2° above or below
- The system will be able to register a collision when it occurs.
- The car shall be able to avoid obstacles that are moving towards the sides of the car.
## Non-functional requirements
- The car shall be able to automatically revert to the angle it was originally going in before it avoided an incoming object.
- The car shall respond to incoming moving objects by moving out of the way within 1 second.
- The car shall continue to move forward for a second or two to ensure it has avoided the sensed the object, coming in from the sides.

## Issues connected with this milestone
[Advanced Obstacle Avoidance Issues](https://github.com/DIT113-V22/group-05/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Advanced+obstacle+avoidance%22)