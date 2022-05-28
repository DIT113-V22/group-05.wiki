To be able to run the application and operate in a virtual environment you need SMCE and Android Studio. With these software's you will be able to run the Arduino sketch within the virtual SMCE environment. 

This guide describes how to install all software needed to run the program, and how to control the emulated car. The three software's needed are SMCE, Android Studio and a Mosquitto broker.

***
### Download links for needed software
- [SMCE](https://github.com/ItJustWorksTM/smce-gd/releases)
- [Android Studio](https://developer.android.com/studio?gclid=CjwKCAjwkMeUBhBuEiwA4hpqEFighyqSFrbE1jHXBRQU-H0CVXCHpShNQRTEq6VM-EWtPzV251FY4BoCo90QAvD_BwE&gclsrc=aw.ds)
- [Mosquitto broker](https://mosquitto.org/download/)
### Installation
- [SMCE](https://github.com/ItJustWorksTM/smce-gd/wiki)
- [Android Studio](https://developer.android.com/studio/install)
- [Mosquitto broker](https://mosquitto.org/download/)
***
## Clone project
### Step 1
Go to the Github repository by following the link below.
```bash
https://github.com/DIT113-V22/group-05
```

### Step 2
Download the project from this link and unzip:

![image](https://user-images.githubusercontent.com/78107177/170818610-254c0170-3730-4bf1-ac93-f365e13e9f5c.png)

### Step 3
Open Android Studio and find the project in the location you saved it in and then press "Open" in the top right corner of the screen"

![image](https://user-images.githubusercontent.com/78107177/170818871-57e06693-ab95-4706-a83b-00a209131366.png)

### Step 4
Select the Android icon and click on "Ok".

![image](https://user-images.githubusercontent.com/78107177/170818792-ad1dc559-403e-4798-b821-0d2fcef57bea.png)

### Step 5
Make sure that you have an Android emulator installed. Information on how to install the emulator can be found here:

- [Android Emulator](https://developer.android.com/studio/run/emulator?gclid=CjwKCAjwkMeUBhBuEiwA4hpqEIKlOnwRPdcSde9d68vmJJlLSF3HWHhrzcTITKNc6CG1fkWv0ecWtBoCgBUQAvD_BwE&gclsrc=aw.ds)

### Step 6
To run the application press the green play button

![image](https://user-images.githubusercontent.com/78107177/170819131-b484299b-ec9f-4865-a046-7127e979b7e5.png)

### Step 7
You should now see the start screen of the app

![image](https://user-images.githubusercontent.com/78107177/170834692-e0e66b88-61ab-4757-9acc-06003798ad9b.png)

***

## Mosquitto
After downloading and installing Eclipse Mosquitto follow the steps found in README-windows.txt in the chosen program directory.
***

## Running SMCE
### Step 1
Locate your project and navigate to the mods folder
```bash
..\group-05\mods..
```
### Step 2
Inside this folder you will find a file called ReadMe.txt. Follow the steps outlined in this file to get started with running the project!
### Step 3
Find your SMCE folder. Click on the mods folder
### Step 4
Drag the "test.pck" file and drop it in the mods folder.
### Step 5
Run your SMCE Godot 
### Step 6
Start your profile and press on the top left corener ("=")
### Step 7
Select a new world called "test/Test". 

If you want more detailed instructions than step 1-7, please refer to the ReadMe file in the mods folder.

***