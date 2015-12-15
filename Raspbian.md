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
**Install ROS Indigo in Raspbian**   
Following tutorial http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi  
Tip: "checkinstall not found" message --> sudo aptitude install checkinstall   
_**Ahora parado esperando SD de 16GB para expandir y continuar en punto 4.2.2. (resolving dependencies)**_  
**Install remote access (pending)**  
**Install Gazebo 5 for Debian (pending)** --> http://gazebosim.org/tutorials?tut=install_other_linux&ver=5.0&cat=install  


 
  
