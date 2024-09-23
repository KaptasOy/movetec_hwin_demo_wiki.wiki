Welcome to the Movetec Hiwin demo machine wiki page!

# Table of Contents
- [Movetec Hiwin Demo Machine](#introction)
- [Component Manufacturers](#componets)
- [Materials](#materials)
  - [Hardware](#hardware)
  - [Software and Manuals](#software)
- [Operation Guide](#operation)
  - [Start the system](#power)
  - [Run a program](#run)
    - [start a program](#start)
    - [hold a program](#hold)
    - [stop a program](#hold)
  - [Shutdown](#shutdown)

***

# Movetec Hiwin Demo Machine Intro <a name="introduction"></a>
The Movetec Hiwin demo machine is shown in the image below. The application in the demo is to utilize the Hiwin Scara Robot to pick up and drop a golf ball from and to Hiwin E2 linear motors cooperatively. This instruction is to let people know the basic operation of the machine which can also be found on our wiki page.

![Figure 1. Movetech Hiwin Demo Machine](https://github.com/user-attachments/assets/d687ed5a-0443-4400-9d94-4add79eb9151)



# Component Manufacturers <a name="components"></a>
The machine is assembled and programmed at [Kaptas Oy](https://kaptas.fi/).

![image](https://github.com/user-attachments/assets/5bc7fef2-b2f8-48a0-9363-a83ec784fe17)

Here is the list of the primary component manufacturers.
![image](https://github.com/user-attachments/assets/cdc736b5-1b78-42e0-8d42-9edcbc8ed240)

# Materials <a name="materials"></a>
## Hardware  <a name="hardware"></a>
The main parts of the machine inclued are [Hiwin Scara Robot](https://www.hiwin.tw/products/multi_axis_robot/rs405.aspx) and [hiwin E2 Linear Motor](https://www.hiwinmikro.tw/en/product/controller-drive/drive-e2).

## Software and Manuals <a name="software"></a>
The software and manuals used for the machine can be found in 
[Hiwin Software and Manuals](https://www.hiwinsupport.com/download_center.aspx?pid=MAR).

### Hiwin Scara <a name="scara"></a>
The software used in this case is Catepillar for Hiwin Scara robot and Thunder for Hiwin E2 linear motors.
When you go to the link above. If it is Hiwin Scara, we have to choose 'Multi-Axis Robot' and 'RS405, RS410'. Catepillar is in the name of Remote Operating Interface System.
And the manual is 'Remote Operating Interface System User Manual' in the list.

### Hiwin E2 <a name="e2"></a>
The software, Thunder, for Hiwin E2 can be found [here](https://www.hiwin.de/en/dlc/hDownloads?q=::downloadBaseCategory:Software) and the manual can be found [here](https://motioncontrolsystems.hiwin.com/en-us/viewitems/ac-servo-drives/e2-series-servo-drives-1).

## Other Learning Materials
Some learning videos can be found in the [Youtube playlist](https://www.youtube.com/@hiwinsingapore8601/playlists).

# Operation Guide <a name="operation"></a>
![Button Description](https://github.com/user-attachments/assets/87168696-fcc4-4fff-b038-c583e7fef07d)

## Start the system <a name="power"></a>
(No clear indicator here to tell if the robot is ready, so we go with roughly time counting)

Main procedures when you power on the machine and start a program:

![Figure 2. the process to power on the machine and start a program.](https://github.com/user-attachments/assets/e2f4b158-eaa6-4c08-8474-58ec1d164b15)

1. Make sure the ball is in M1 (Note: not necessarily when restart the program when the machine is already on);
![image](https://github.com/user-attachments/assets/cea1c8e0-2b7c-427b-9f73-ae4ec15344a8)
2. Switch the power on, make sure all the gates are properly closed and locked;
3. Wait for around 1 min 50 seconds for the Hiwin Scara robot controller to be ready;
4 Release all the emergency stops and click reset button (this will take around 50 seconds if there are errors).
After all these, the system is ready.

## Run a program <a name="run"></a>
Make sure the system is ready before running any program.
### Start a program <a name="start"></a>
Press the start button. Note: no need to put the ball at M1 every time we restart the program. It is only necessary when we power off and, on the machine.
 
### Hold a program <a name="hold"></a>
Press the hold button and press again to resume the program.

### Stop a program <a name="stop"></a>
Press the stop button to terminate the program's execution. Please note that it is advisable to stop the program when the ball is not held in the gripper, as there is currently no button to release the gripper. Consequently, removing the ball from a closed gripper, although feasible, is not recommended due to the potential for damage.
	
## Shutdown the system<a name="shutdown"></a>

![Figure 3. the procedure to shutdown the system](https://github.com/user-attachments/assets/63cf4ca5-96e2-43f0-b877-7cbfdd175b9b)

Note: Before powering off the machine, please make sure that the ball is stopped at M1.
1. Press the emergency stop;
2. Press the controller shutdown button and wait for around 50 seconds;
(the shutdown button is inside the E2 controller cabin)
3. Switch power off.




