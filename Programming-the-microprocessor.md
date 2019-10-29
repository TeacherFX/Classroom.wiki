# Programming the microprocessor
Download the latest <a href="https://www.arduino.cc/en/main/software">Arduino IDE</a>
<br>
## Adding ESP32 Firebeetle to Arduino
1 - Go to <b>File -> Preferences </b><br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Preferences%20selection.png)
<br><br>
2 - Copy: <b>https\://dl.espressif.com/dl/package_esp32_index.json</b> and paste it into the Additional Boards Manager URLs <br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Preferences.png)
<br><br>
3 - Go to <b> Tools -> Boards Manager </b><br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Board%20manager%20Menu.PNG)<br><br>
4 - Type ESP32 into the search bar and install the esp32 by Espressif Systems <br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Board%20manager%20ESP32.PNG)<br><br>
5 - Go to <b> Tools -> Boards </b> and scroll down the list until you find FireBeetle -ESP32<br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Select%20FireBeetle.png)<br><br>
6 - Select which port your FireBeetle is on<br>
Tip: If there are multiple options, take note of which ports are available, click out of the Tools menu (To refresh the options), unplug your Firebeetle from the computer and check the Ports again to see which port is missing, this will be the port that your Firebeetle is on.<br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20Port%20selection.PNG)<br><br>
7 - Go to <b> Tools -> Manage Libraries </b><br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20libraries%20manager%20Menu.PNG)<br><br>
8 - Search DHT and install Version 1.2.3 of the DHT sensor library by Adafruit Version 1.2.3<br>
![](https://github.com/TeacherFX/Images/blob/master/Arduino%20dht%20V1.2.3.PNG)<br><br>
9 - Copy and paste the code from <a href="https://github.com/TeacherFX/Classroom/blob/master/main.ino"> <b><u>Here</b></u> </a> into your sketch and save.
