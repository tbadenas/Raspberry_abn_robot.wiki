# Raspbian preparation

Necessary files in folder **/software_needed**

**RASPBIAN JESSIE** Download from https://www.raspberrypi.org/downloads/raspbian/    
SD image installation in SD Card with USB connector and software **ApplePI-Baker** from mac (version El Capitan)   
Configure hostname, keyboard settings, wifi, localisation   
Overclock High 1000 Mhz / GPU memory 128   
**sudo raspi-config** to extend SD card capacity beyond default 2GB to all SD card capacity (taking user partition)  
**sudo apt-get update**  
**sudo apt-get upgrade**   
Install gedit **sudo apt-get install gedit**      
Remove LibreOffice --> http://askubuntu.com/questions/180403/how-to-uninstall-libreoffice    
**Install OpenCV 3.0** following tutorial http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/   
Skipping the part about virtual Python environment use, git installation (already in distribution)    
Necessary because of Jessie, Python 3.0 & last OpenCV version combination   
Backup with ApplePi-Baker: _**bkp_after_OpenCV.zip**_   
**Install ROS Indigo in Raspbian**   
Following tutorial http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi   
Also http://jorgbosman.eu/Robot_Operating_System_on_Raspberry_Pi    
Issue: "checkinstall not found" message --> sudo aptitude install checkinstall   
Issue: before compile ROS increase SWAP size from 100 to 1024 in /var/swap (SD card)   
--> free -h shows real swap (100)   
--> sudo gedit /etc/dphys-swapfile --> CONF_SWAPFILE=1024 & reboot  
Free space check  --> **df -Bm** about 9,5GB used  
Backup with ApplePi-Baker: _**bkp_after_ROS.zip**_  
**Install remote access with tightVNC server**  -> https://www.raspberrypi.org/forums/viewtopic.php?f=49&t=50698   
Hostname -I -> para saber la IP  
**Clients list** --> https://help.ubuntu.com/community/VNC/Clients  
In mac RealVNC http://www.realvnc.com/download/get/1775/ -> execute with IP:1   
**Install Arduino 1.6** -> sudo apt-get install arduino (v.2.1.05)    
**Install Gazebo 5 for Debian (failed)** --> http://gazebosim.org/tutorials?tut=install_other_linux&ver=5.0&cat=install      
**Install Moveit! (failed)** -> http://moveit.ros.org/install/  -> From source in ros_catkin_ws directory 
**Install iPython**  -> https://ipython.org/ipython-doc/2/install/install.html (execute with iptest)  



 
  