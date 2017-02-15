Welcome to the LCD-show wiki!
Raspberry Pi LCD
Driver installation instruction (online installation)
This manual is applicable to all series of Raspberry Pi LCD, Raspberry Pi board should be connected to Internet during the installation.
*****************************************************************************************************************
##Step 1, Install Raspbian official image                                    
1) Download the latest Raspbian Image from the official website: https://www.raspberrypi.org/downloads/<br>
2) Format TF card by SDFormatter<br>
3) Burn the official image into TF card by using Win32DiskImager.<br>
*****************************************************************************************************************
##Step 2, obtain the LCD driver                       
1) Log onto the Raspberry Pi users system to command line (The initial user name: pi Password: raspberry)<br>
2) Get the newest driver from GitHub(Raspberry Pi LCD should be connected to internet)<br>
```c
git clone https://github.com/goodtft/LCD-show.git
chmod -R 755 LCD-show
cd LCD-show/
```
*****************************************************************************************************************
##Step 3, According to your LCD's type, excute:
####In case of 2.8" LCD
```c
sudo ./LCD28-show
```
####In case of 3.2" LCD
```c
sudo ./LCD32-show
```
####In case of 3.5" LCD
sudo ./LCD35-show

####In case of 3.97" LCD
```c
sudo ./LCD397-show
```
####In case of 4.3" LCD
```c
sudo ./LCD43-show
```
####In case of 5" LCD
```c
sudo ./LCD5-show
```
####In case of 7inch(B)-800X480 RPI LCD
```c
sudo ./LCD7B-show
```
In case of 7inch(C)-1024X600 RPI LCD
```c
sudo ./LCD7C-show
```
####If you need to switch back to the traditional HDMI display
```c
sudo ./LCD-hdmi
```
*****************************************************************************************************************

###Wait for a moment after executing the above command, then you can use the corresponding raspberry LCD.