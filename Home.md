# Welcome to the WALB ( Wireless Attack Launch Box )  wiki!#
## What is WALB ?
* WALB is a Raspberry Pi-2/3 and HackRF based lunch box size portable RF signal generator.
* The intended purpose of the WALB development is to test or demonstrate the security issue of wireless devices and location based applications.
* By preparing a I/Q binary data, it is possible to generate any signal in the frequency range available to HackRF.
* For GPS and ADS-B, real time signal generator module is included in WALB.
* It uses HackRF as a SDR unit with enhanced GPS-SDR-SIM for GPS signal generation.
* It has a 8x2 LCD and a rotary encoder with two color LED and a push switch for the operation of WALB.
* Since WALB works with battery powered, you can use it any where you like.
* Adding new simulation scenario or signal generation, it can be achieved by SSH login and simply edit the menu items using your favorite text editor. 
* When you want to add new function, you simply need to edit and add TEXT menu items specifying the script file name to start. The script file usually include I/Q binary file name, frequency, and sample rate.
* If you prepare an external program to generate the I / Q signal in real time,you can also add the program and/or script in the menu. 
* You can set or chose GPS spoofing scenario by predefined user motion and/or date & time.
* Since the Radio regulation is different from one country to another, when you run the test, you have to follow your regional  regulation.

![PICT](https://github.com/crescentvenus/WALB/blob/master/images/WALB.gif)
# Prerequisites.
## software
You need to install GPS-SDR-SIM,HackRF host tools, and WireringPi on RaspberryPi.<br>
Rapsberry Pi3 is highly recomended for better performance of the real time signal generation.<br>
The installation instruction links are as follows.<br> 
RaspberryPi:
https://www.raspberrypi.org/<br>
GPS-SDR-SIM: 
https://github.com/osqzss/gps-sdr-sim<br>
HackRF:
https://github.com/mossmann/hackrf<br>
WireringPi:
http://wiringpi.com/download-and-install/
<br>
## major parts
* Raspberry Pi 2 or 3
* HackRF
* Illuminated Red/Green Rotary Encoder ( such as from Sparkfun).
* 2x8 LCD with I2C I/F
* mobile battery

### Pin assignments and schematic 
<pre>
/* Raspberry Pi 2/3 GPIO wireringPi */
 #define A     0   // encoder A
 #define B     1   // encoder B
 #define RED   2   // LED RED
 #define GREEN 3   // LED GREEN
 #define SW    4   // Push SW
</pre><br>
<table><tr><td>Block diagram</td><td>Rotary encoder</td><td>LCD</td></tr>
<tr><td>
![PICT](https://github.com/crescentvenus/WALB/blob/master/images/schematic.png)<br>
</td><td>
![PICT](https://github.com/crescentvenus/WALB/blob/master/images/rotary_enc.png)<br>
</td><td>
![PICT](https://github.com/crescentvenus/WALB/blob/master/images/LCD.png)<br>
</tr></table><br>

# Example of cable connection test setup.
<img src="https://github.com/crescentvenus/WALB/blob/master/images/test_setup2.png" width="480px"><br>

# Example of generated I/Q signals
![PICT](https://github.com/crescentvenus/WALB/blob/master/images/iq_signal.png)<br>
![PICT](https://github.com/crescentvenus/WALB/blob/master/images/adsb_wave.png)<br>
https://www.youtube.com/watch?v=z96sjSfNuvs&feature=youtu.be<br>
# Usage demo video links.<br>
* Interactive location setting demo<br>
https://youtu.be/vxoXGZe879g<br>
* GPS spoofing against Car Navi.<br>
https://www.youtube.com/watch?v=YwJCk-ne4R0<br>
* Wireless Attack Launch Box operation demo. (Length: 3 minutes)<br>
https://www.youtube.com/watch?v=SIPCqLmJFig<br>
* Real time GPS signal generation by WALB. (Length: 2 minutes)<br>
https://www.youtube.com/watch?v=-V4KLIqEzQg<br>
* GPS time spoofing demo intended to test GPS week number rollover issue. (Length: 140 seconds)<br>
https://www.youtube.com/watch?v=mEU5RjRJ2lI<br>
* ADS-B replay attack demo.( Length: 2 minites)<br>
https://www.youtube.com/watch?v=APc1hreOkYU<br>
* Wave form of fake ADS-B signal<br>
https://www.youtube.com/watch?v=V56v5p01J9o<br>