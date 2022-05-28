**MQTT (MQ Telemetry Transport)**

The communication between the android application is happening through the MQTT broker. We both publish and subscribe to topics in both the Arduino sketch and in the android application. Within the application we have the MqttClient class that handles most of the communication on the app side. Some of the logic will also be found in the MainActivity class within the android application.

**Smartcar.ino**

Within this file we have most of the logic dealing with our features such as the obstacle avoidance, collision detection and other metrics connected to the smart car. In this file we are constructing the different sensors used such as the ultrasonic sensors and the gyroscope. The ultrasonic sensors are used to decide on distances to other objects such as trees and other moving vehicles. We also have a last will method within the Arduino sketch that decides on how the car will behave in case we loose connection to the app.

**Android Application**

The major parts of the Android application are the following:

* The MainActivity class: Much of the logic on the application class is defined within this class since it is the main screen of the application, and is therefore the screen the user is interacting with most of the time. It contains the logic for the popup screen when a collision occurs and the functionality for calling and messaging the an added emergency contact.

* The fragments directory contain the classes for the side menu. Within this menu we handle the registration and login functionality of the user. From this view the user also can access the added and emergency contacts, and they can be removed if the user wishes to do so. 

* The Model package contains the the classes for constructing a user of the application, and an emergency contact.

* The DataBaseHelper class contains the logic for adding and removing emergency contacts to the implemented SQlite database. This is also the class the builds the currently used local database.

* The JoystickView contains the logic and visuals for the implemented joystick that the user uses to control the car on the user GUI. 


**Use case diagram:**

![User case diagram drawio](https://user-images.githubusercontent.com/78107177/170840008-4c12bffe-f131-4a6a-93e3-4bc9966d6f86.png)

**Class diagram:**

[safetyfirst.androidapp.safetyfirstcontroller.pdf](https://github.com/DIT113-V22/group-05/files/8791807/safetyfirst.androidapp.safetyfirstcontroller.pdf)


