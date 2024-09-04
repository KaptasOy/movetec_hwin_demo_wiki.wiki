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

![Figure 1. Movetech Hiwin Demo Machine](https://github.com/KaptasOy/hiwin-movetec-fair/assets/139103050/fe7e088b-3305-4030-bc91-d4305cdbe552)

# Component Manufacturers <a name="components"></a>
The machine is assembled and programmed at [Kaptas Oy](https://kaptas.fi/).

![image](https://github.com/user-attachments/assets/8056cbe3-6eed-47fa-a658-78555213c4ec)

Here is the list of the primary component manufacturers.
![image](https://github.com/user-attachments/assets/64afe427-94ce-4e70-a232-4fb421397212)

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
![Button Description](https://github.com/user-attachments/assets/a8240e47-c035-4532-b4b8-164f2389bd53)

## Start the system <a name="power"></a>
(No clear indicator here to tell if the robot is ready, so we go with roughly time counting)

Main procedures when you power on the machine and start a program:

![Figure 2. the process to power on the machine and start a program.](https://github.com/user-attachments/assets/7a6a17df-00d1-4557-996f-32ba50a2423f)

1. Make sure the ball is in M1 (Note: not necessarily when restart the problem after the power is already on);
![image](https://github.com/user-attachments/assets/e3bf5ae2-87e3-4868-b0d0-6f7f49041afb)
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

![Figure 3. the procedure to shutdown the system](https://github.com/user-attachments/assets/a7cce427-9188-48da-a2cd-7b2c0ae72dab)

1. Press the emergency stop;
2. Press the controller shutdown button and wait for around 50 seconds;
(the shutdown button is inside the E2 controller cabin)
3. Switch power off.




