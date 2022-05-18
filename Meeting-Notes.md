## 📝Entry 11
Date: 2022-05-18

Attendance: Albin, Erik, Liam, Sepehr, Ossian, Felix, Maja Linder(TA), Alexandre Rancati-Palmer(TA), Leila Bencheikh(TA)
 
**Presentation:**

We showed the new map, its autonomous cars and the new speedometer.
We briefly discussed the issues with presenting over zoom.
We showed the improved emergency contact with general quality of life improvements.
We mentioned the new use of ultrasonic sensors instead of lasers.
We also discussed our plans of merging and implementing the design changes made in the prior week and improving upon the email and phone features, fixing bugs and ensuring a viable product is complete by the end of the project.

**Discussion:**

Leila pointed out the git functional requirements were for the most part not did not related to the system enough and that there should be diagrams both on a high level like use case diagrams but also more technical diagrams. Both types should be found in the wiki.

**Final words and advice:**

It is stressed that documentation is the cornerstone of any good project and that we will be judged just as much on it as the actual program. And most of the template already exists in what has been done thus far.
It was suggested that we would show some of this documentation in the next meeting.


Notes: Ossian

## 📝Entry 10
Date: 2022-05-11

Attendance: Albin, Erik, Liam, Sepehr, Ossian, Felix, Maja Linder(TA), Alexandre Rancati-Palmer(TA)

**Presentation:**

We showed the new joystick and explained how it worked. 
We demonstrated the new emergency contact feature and explained the use of SQlite, the current limitation of not being able to send emails yet and the lack of formating checks.
We also showed the vehicle's new default safety feature of backing up after a near crash.

**Discussion:**

We expressed our wish to focus on design and fine tuning for the rest of the week without objections from the TAs.
Alexandre advised adding and expanding on user registration as the current design is lacking in coherence.

**Final words and advice:**

Overall the work thus far was considered very good, although alexandre stresses the use of concrete terminology and avoidance of assumptions in all things.
In regards to the lag issue no extensive help can be offered but the advice is to limit the intake of data from the vehicle for when it is needed and look out for possible memory leaks.

Notes: Ossian

## 📝Entry 9
Date: 2022-05-09
Attendance: Albin, Erik, Liam, Sepehr, Ossian, Felix

Liam working on adding more sensors, incoming avoidance functionality.

Felix will be working on crash detection and speedometer

Albin figuring out joystick the delay issue with joystick and will get started on a map.

Erik is adding new file structure to the app, implementing the new code for the camera and fixing API 32 issue.

Erik and Sepehr will work on trying to implement Sepehrs code for the menu on Tuesday 2022-05-09. Starting at 13:00.



 Notes: Erik Lindmaa

## 📝Entry 8
Date: 2022-05-02
Attendance: Albin, Erik, Liam, Sepehr, Ossian, Felix

**Sepehr:**
Sepehr is working on a registration feature right now, the branch is called "Registration", he will also add issues to the milestone. It will be associated with the emergency system milestone. 

**Erik:**
The emergency feature, adding an emergency contact, adding an SQL light database (it works like an arrayList). He will be assisted by Felix and Sepehr. 


**Albin:** 
Implement "lastWill" method for the car. When the car loses its connection to the MQTT it will have a behaviour. If the car will lose its connection then we want the car to have a behavior so it drives to safety or slowly stops.  

**Ossian:** 
IDE isn't working, need to reinstall it. Been studying on the joystick, should be able to implement it once the ide is working again. 

**Felix:** 
Felix has been working on a button so the user can turn on and off the automatic stop feature (when for example parking the car, the user will want the full control of the car). He will assist Erik with the emergency feature. 

**Liam:** 
Infrared sensors on each side of the car. He has a difficulty adding the ultrasound sensors. There are blind spots at the edges of the car. He will add behaviour to the sensors. This branch is called "incoming avoidance".  


 Notes: Albin Karlsson

## 📝Entry 7
date: 2022-04-27
-all participate

Review the different issues that we all split up to do for sprint to.
Shared what we did

Fix the gitignore issue with not getting rid of vscode folder.

Agreed to create another issue for when the car loses connection

Decided on a color scheme is below

![firefox_Kjt21KEni0](https://user-images.githubusercontent.com/101330774/166686718-0f8e0281-d114-4a1d-861b-510f17fffbc4.png)

## 📝Entry 6
Date: 2022-04-25

##### Agenda
- How to go forward coming week.

Present: Albin, Erik, Liam, Sepehr, Ossian, Felix

##### Notes:
- Starting on Sprint 2:
	- Joystick functionality, gauge control.
		Work on this: Albin
	- Design of app.
		Work on this: Ossian
	- Activate/Deactivate breaks.
		Work on this: Felix
	- Basic emergency contact system.
		Work on this: Sepehr, Erik

 Notes: Erik Lindmaa

## 📝Entry 5 

Present: Albin, Erik, Liam, Sepehr, Ossian
Agenda: 
- [ ] Finish sprint 1 by friday
	- [ ] Finish the basics of the app 
		Work on this: Albin, Erik
	- [ ] Connect MQTT 
		Work on this: Felix
	- [ ] More advanced obstacle avoidance 
		Work on this: Liam, Ossian  
	- [ ] Stop button functionality
		Work on this: Sepehr 

 Notes: Albin Karlsson 

## 📝Entry: 04
Date: 2022-04-14
##### Agenda
- Attendance
- Erik has some points to discuss
- Discuss what to complete by Wednesday (21st)

##### Notes
- Albin, Erik, Felix, Sepehr and Liam are attending this meeting.\
- Eriks points:
	- Change from kotlin to java on android app?
		- The five attending members decided to change to Java for the app.
	- We will design app screens using a program like figma.com
- 'Basic obstacle avoidance' and a majority of 'car control' milestone should be done by the 21st. 
- Optional meeting on the 19th to work together at campus.

## 📝Entry: 03
Date: 2022-04-05
##### Agenda
- Attendance
- Plan meeting with TAs
- Milestones due date
- Other questions?

##### Notes
- Everyone is attending todays meeting. 
- Basic obstacle avoidance, car control (API) and GUI for app will be done by the 20th.
- TA meeting plan
	- Created a couple slides for the meeting

## 📝Entry: 02
Date: 2022-04-04
##### Agenda
- Attendance
- Plan meeting time with TAs
- Discuss feedback from teachers/TAs
- Plan this week/work distrobution
- Other questions

##### Notes
- Everyone is attending todays meeting. 
- TA meeting at 1pm - 1:20pm
- Decided to go through the milestones for sprint 1
	- Felix and Ossian fixes Car control (API)
	- Albin and Sepehr fixes basic obstacle avoidance
	- Liam and Erik fixes the GUI for app
- Meeting online Tuesday 1pm
	- Start working on obstacle avoidance assignment

## 📝Entry: 01
Date: 2022-03-30  
Agenda: Creating the Milestones  
Attendance: Albin, Liam, Felix, Sepehr, Erik  

Today we met at Lindholmen campus. We created all the milestones and will publish them on the wiki.  