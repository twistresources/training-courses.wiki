
In this short course you work with an AR4 Robot, designed by Chris Annin of Annin Robotics.

![2024-07-31_09-09-23](https://github.com/user-attachments/assets/132ec05f-6f4e-4d56-b40a-4e8fd9a0bcaa)

Chris had a career in robotics until he became a farmer and designing robot kits for research and educational purposes. A video about him [here](https://www.youtube.com/watch?v=nR77Pu9I7_s).

Details about his robots can be found on his [website](https://www.anninrobotics.com/) and [Youtube channel](https://www.youtube.com/@anninrobotics).

This course is hands-on, with Phil guiding you through the robot's use. These notes are an agenda, rather than specific instructions.

## 1. WARNING !!!

___For the safety of yourself, and of the robot itself, it must be treated with respect.___

- THE ROBOT CAN MOVE QUICKLY.
- IT CAN MOVE UNEXPECTEDLY WITHOUT WARNING.
- IT CAN BE VERY STRONG.
- IT HAS THE ABILITY TO DESTROY ITSELF.

Do not test the limits of it's movement, or try to push the gripper through the base board.

- DO NOT TEST THE GRIPPER'S STRENGTH WITH YOUR FINGER !!!
- DO NOT STAND CLOSE WHILE IT IS POWERED ON !!!

There is a red emergency button to stop the robot if it starts doing the wrong thing.
If necessary hit the power switch.

![2024-07-31_09-34-39](https://github.com/user-attachments/assets/a7caa229-9706-494f-93b0-15135f54ae86)

Ok, with the warnings done, let's have some fun...

## 2. About the AR4 Robot

- About the robot
    - 6 _Degrees of freedom_
    - About Stepper motors
        - discrete steps
        - determining position (encoders)
        - drivers (a look inside the box)
    - Actuators
        - pneumatic
        - servo
    - Processors
        - mini PC running Windows to control the motors
        - robot arm (arduino)
        - actuators (arduino x2)
    - How the processors actuate the motors, etc
    - Serial communication
- Coordinate systems
    - joints
    - x, y, z, ?, ?, ?
    - tool-relative



## 3. Install Remote Desktop Client
References:  
https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-mac


There is a small screen for the Windows PC, but it's easier to use Microsoft Remote desktop from your laptop.

Only one person can control the robot at a time.

a) On your laptop, download _Microsoft Remote Desktop_ from the App Store.

![2024-07-31_09-46-21](https://github.com/user-attachments/assets/81679177-130e-41cb-813e-b7f509c9e767)

b) Start the Remote Desktop app and create a new connection. You will need to connect to the same wifi network as the robot, and the
IP address, username and password should be displayed next to the robot.

## 4. Getting Started

References:
https://www.anninrobotics.com/tutorials  

Once connected, start the AR4 software.

- Using the robot
    - Once again...
        - It can hurt you!
        - It can move unexpectedly!
        - It can move fast!
        - Be ready to use the red button
        - Keep a watch for loose wires or parts
        - Do not let it overshooting it's natural limits
    - Turning on and off (be careful!)
        - Support the robot
        - May move the joints gently if turned off
    - calibrating
        - why
        - how (the microswitches)
    - Moving to a position (jogging)
    - [Programming with AR4 program language](https://www.youtube.com/watch?v=G1nNh6MS-Gc)
    - The actuators
        - servo
        - pneumatic
#### Exercise 1
Create a small program to cycle between points
- watch out for errors
- Phil will show you how to clear them

#### Exercise 2
Create a small program to move a block between A and B

## 5. About Kinematics
References:
https://www.youtube.com/watch?v=FNuiNmoqaZM

Kinematics is the complex mathematics used to calculate the positions of the joints required to place the gripper arm in a specific location.

It is rather complicated - you don't need to understand the maths, but it is useful to understand what the maths does.


## 6. Controlling the robot from python

- download the AR4 source code
- walkthrough
- Locate the functions to move the robot position

- Create a small program to move blocks from one place to another

## 7. Exercise / Challenge
1. Create an AR4 program to do a Little dance
    - waving hello
    - Japanese-like fan dance
    - other ideas

2. Replicate the movements from a python program (we will use them later)

## 8. Long term multi-team project
Build a Digital Clock
- seven segment displays
- View my Javascript program to determine segment changes
- Mount the panel tangentially to joint J1
- determine positions A and B using AR4 jogging
- maths to calculate the segment positions
- write a python program to place blocks into the segments (using the maths)
- Algorithm to place the blocks on the base when not in use
- Full digital clock

## 9. Useme.tv
This is another long term goal - Allowing the robot to be controlled using the Useme.tv software.

[A video on Useme.tv](https://www.youtube.com/watch?v=eiubbMXZ0kw&t=1s)

This project was shut down almost ten years ago, so it will need to be resurrected.

- Fire up the backend server.
- Get the client library working.
- Convert the library to python.
- Work out how to display the QR code, and also access the robot's serial port, on the control software.
- Design a user interface.
- Send commands to the robot.
- Checks to ensure the robot is working correctly.
