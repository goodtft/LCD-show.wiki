1, Install Xinput<br>
You need to install the LCD driver first beforce this Step,<br>
follow the document <How to install the LCD driver (En).pdf><br>
```cd /boot```<br>
```cd LCD-show```<br>
```sudo dpkg -i -B xinput-calibrator_0.7.5-1_armhf.deb```<br>
 
2, execute the command of the touch calibration:<br>
```DISPLAY=:0.0 xinput_calibrator```<br>
The screen will pop up touch calibration display, and now use the touch pen click successively four calibration points to complete the calibration.<br>
New touch parameters would be shown after the calibration, as follows:<br>
 
3, modify the touch parameters after calibration and save<br>
```sudo nano /etc/X11/xorg.conf.d/99-calibration.conf```<br>
As following:<br>
 
Note: Only the resistive touch screen needs to be calibrated, 7”and 10.1”capacitive touch screen do not need to do calibration as this page.<br>
