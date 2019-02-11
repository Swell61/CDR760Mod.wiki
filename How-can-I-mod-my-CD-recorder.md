
**Warning**

I am **NOT** an electronics engineer. I have no training whatsoever in electronics, I am a hobbyist, and a beginner one at that. If you decide to follow these instructions and mod you CD recorder, you are doing so at your own risk. :upside\_down: 

You will need:
* An Arduino (Stick to an Uno or a Nano. I'd use a Nano as its smaller)
* 4 pieces of wire (I used an old USB cable)
* Soldering iron (plus solder)
* Some tape (to secure the Arduino)
* A diode
* A resistor (100 ohm.) Optional

1. Take the top off the CD recorder and remove the CD transport with the main board underneath.

2. Solder your 4 wires to the points shown in the image below (red - +5V, black - ground, green - data clock, white - data). I have included a shot of the entire board in the repository, you can download it and zoom in (you can also click [here](uploads/60afe11137137cb15304815686a0a4ed/solder_points.jpg)). 

**Note:** If you are using an old cable as I did, make sure you don't leave any shielding poking out of the end of the cable (I snipped it off and covered the end in electrical tape).  

**Also note:** Be *very* careful when soldering to these pads. Because I had to desolder the leads I used for testing and then solder my final wires on, I applied more heat to the pads than you should. If you apply too much heat (like I did on two of them), you will lift the pads. This is bad, not something you want to do as a beginner (and if you're not a beginner, I suspect you know how to avoid it :wink: ). Be as quick as you can when soldering the data and data clock wires to minimise heat build-up.

**Also also note:** You should add strain relief to the cable to minimal weight is on the solder joints. I zip-tied my cable to a hole in the side of the transport housing.
![solder_points_zoom](uploads/d812906c41a4a4ae362fe1749ff94736/solder_points_zoom.jpg)

3. Download the Arduino IDE from [their website](https://www.arduino.cc/en/main/software) and install.

4. Download [CDR_760_hack_clean.ino](https://gitlab.bingbong.epac.to/Samwell61/cdr760hack/blob/master/CDR_760_hack_clean/CDR_760_hack_clean.ino). (Click the little cloud button at top right)

5. Open it (it will tell you it needs to be in a folder called CDR_760_hack_clean which is fine)

6. Plug your Arduino in, go to Tools > Port and make sure you select the COM port that your Arduino is plugged into (if you're not sure, make note of the COM ports that appear, unplug the Arduino, open the menu again and your Arduino should be the one that disappeared. Plug the Arduino back in and select that port). Also, go to Tools > Board and makes sure that the board is set to the Arduino you are using (probably either Uno or Nano).

7. Click Upload (the arrow pointing to the right next to the check mark at the top). The code will then be compiled and loaded onto your Arduino. (If you have a Nano and this fails, try going to Tools > Processor and changing it to ATmega328P (old bootloader) and trying again).

8. The next steps vary on how you want to do it. I make a little project board up with some headers so I can plug and unplug the Arduino and remove it without de-soldering anything. You can just solder the components/wires directly to the Arduino if you want.
**Note:** When testing when using the SPI MISO pin from the Arduino, I found that without the diode, when I connected MISO to the data line, the signal disappeared. I presume it went to ground through the MOSI pin. Adding a diode fixed this. I don't know whether that is still required when using the digital pin, I presume pin
**Also note:** The resistor is there to limit the maximum current that the Arduino can draw to 50mA. The Arduino probably only uses a bit over half of that, so the resistor is not required. However, you can still include it. I have no idea how much current the +5v rail in the CD recorder can supply

* Arduino MOSI - White wire
* Arduino SCK - Green wire
* Arduino Digital Pin 9 - anode diode cathode - white wire
* Arduino 5V - Resistor - Red wire (you can provide power to the Arduino through the 5V pin)
* Arduino GND - Black wire

![arduino_nano_layout](uploads/be08fb81bfd30de7febc4607b118a99f/arduino_nano_layout.png)

Here you can see my project board. I used the ICSP header instead of D11 (MISO), D13 (SCK), 5V and GND, you can use either.
![project_board](uploads/792f5a0716322da6108e623ba7ce5593/project_board.jpg)

9. Put it all back together! Make sure you secure the Arduino down so it can't flap about inside the CD recorder. Isolate the Arduino from any metal parts (eg if you're sticking it down to the chassis as I did)

Here it is installed in the CD recorder (note the highly professional combination of electrical and sellotape to secure the project board :laughing:. I used cardboard and more electrical tape to isolate the bottom of the project board from the metal chassis). You might want to keep it further away from the power supply to prevent interfearance/noise, however, I have had no issue with my installation and I think it looks neat and tidy.
![_D8H2107-min](uploads/873c08297621368d34cb330c321fc485/_D8H2107-min.JPG) ![_D8H2111-min](uploads/a4e2b34e780db65f3e0c26df0968d06a/_D8H2111-min.JPG)