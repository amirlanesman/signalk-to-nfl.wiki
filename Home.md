# General
Welcome to the signalk-to-nfl plugin wiki

# Installation
## Installation on Victron Energy VenusOS devices
### Prerequirements
1. VE device is connected to the internet
2. VE device is connected to the NMEA2000 bus
### Installing on VE Octo GC (same as Venus GX) - Cebro is similar
1.	Install FW 2.90 or later
2.	Go to Settings → Firmware → Online updates → Image type:
![image](https://user-images.githubusercontent.com/86628605/207375966-2793e787-80ef-4c5d-883e-81ab5a3199dc.png)
3.	Now, change the Image type to Large. 
4.	Go one menu up, and Check for a new version and install that.
![image](https://user-images.githubusercontent.com/86628605/207376085-007e66fb-f5cc-49b8-a4f8-f0d38a76115c.png)
5.	To verify that it is upgraded to Large check after reboot, that the “Venus OS Large features” menu is available under “Settings”, do not panic. It can take up to 5min till all services are started. It is a tiny cpu. 
![image](https://user-images.githubusercontent.com/86628605/207376201-072cad5f-83ac-4e29-b8d8-fcb11a20d8da.png)
6.	Enable N2k support in your VE machine
![image](https://user-images.githubusercontent.com/86628605/207376264-6063dcae-b72c-4ec5-b1a1-084097ea480e.png)
7.	Enter the Menu and enable SignalK
![image](https://user-images.githubusercontent.com/86628605/207376316-ae2dd2d5-b835-4f30-a69b-312c8acc5b69.png)
8.	Access the SignalK server by http://<IP_of_VEmachine>:3000/
![image](https://user-images.githubusercontent.com/86628605/207376410-2073be82-68c5-44e7-a00a-2f212c232e06.png)
9.	Check that Your N2K connection works and you see a Position “Data Browser”, look for navigation.position
![image](https://user-images.githubusercontent.com/86628605/207376462-1d522811-5101-40a5-85e6-b3a9816148b8.png)

