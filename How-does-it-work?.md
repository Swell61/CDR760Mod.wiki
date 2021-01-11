So... how does the mod work?

First, a quick introduction into how CD recorders know whether they are reading an 'audio' disc or not.
CDs have a header that contains information about the CD, split into ATIP frames that are 3 bytes each. This information includes things like CD type (Writeable/Re-Writeable), laser power for writing to the disc, etc. One of the pieces of information held in the ATIP frames is called the 'Disc Application Code', which tells CD recorders whether the disc that it is reading is an 'audio' CD-R/RW or not. This ATIP frame is the first 'Special Information' frame, which can be identified by putting the first bit of each of the three bytes together to make `101`.

![ATIP Special Infomration 1 frame](uploads/b4625d8d03ef5877e10a1e0f4299613c/ATIP_SI1.PNG)

The Disc Application Code takes up the remaining 7 bits of the 2nd byte and is the only thing that differentiates a regular CD from an 'audio' one. The first of the 7 bytes represents whether the disc is for 'unrestricted use' (an audio disc), or 'restricted use' (a non-audio disc). If it is 1, the disc is unrestricted, if it is a 0, the disc is restricted. 

![Audio CD-RW](uploads/5d54413b5f741d3821b570d5684d800b/CD-RW_Audio.PNG)*Audio CD - Second byte is `0b01000000`* 

![Non-audio CD-RW](uploads/28e941102328ba3c942715e650c2aaab/CD-RW_non_audio.PNG)*Non-audio CD - Second byte is `0b00000000`*

The remaining 6 bits are reserved and I have not found any information as to whether they are used at all or not. I did test this by outputting `0b01100000` and the CD recorder didn't appear to do anything other than recognise the disc as an audio disc. I will include the specification document (ECMA-395) in the repository, where you can find more information about ATIP frames.

So then, what can we do to make the CD recorder accept a regular data disc as an audio one? Well, since a regular CD has a Disc Application Code of all 0's, we need to inject a signal into the data line to make it appear to the CD recorder that the code is actually `0b01000000`. 

First, we need to be able to recognise when the correct ATIP frame is being transmitted ('Special Information 1'). The data goes between two chips, one called the TDA1371 (pins 24 and 26 on chip 7245 in the service manual), the other called 'CD65W' (pins 37 and 54 on chip 7170 in the service manual). I said earlier that the frames are 3 bytes long. They are actually transmitted in blocks of 4 bytes, not 3. I'm not sure why this is, I suspect it is something to do with the TDA1371, but there is no datasheet available online to confirm this. Whatever the reason, it allows us to detect which frame is about to be transmitted because the first byte is an indicator as to which is coming next. In all my tests, the ATIP frame SI1 (Special Information 1) is always prepended by the byte 0x0A (and it counts up in 2s for each SI and AI frame following). 

![Prepended with 0x0A](uploads/c9201a2d6149f4f01cd75387fc7ffe1d/prepend_0A.PNG)*Data transmitted in 4-byte chunks, not 3*

The data is being transmitted serially and appears to be a one-way SPI bus (ie clock and MOSI). That's perfect because my weapon of choice for this project was the Arduino Nano, which has an SPI. A problem I ran into is that the standard Arduino library doesn't support slave mode, but the code for controlling the SPI data register manually is self-explanatory and should be easy to follow. 

At first, I tried using the Arduino's SPI interface to output the byte `0x40 (0b01000000)`. This almost worked, however, I ran into two issues. 

1 - Some weird 'noise' on the output. The Arduino output should be completely silent, apart from the single byte of data when required. As you can see in this image, there is a random spike every time there is activity on the bus. This is likely caused by issue 2.

![Many random spikes](uploads/24446af1b67526a44dab2ac91973538b/many_random_spikes.PNG)

2 - The Arduino didn't always process the data in enough time to set the SPDR to either `0x0` or `0x40`, so it would output the byte that it received last. (**Note:** In the following image, the MOSI and MISO lines are incorrect. MOSI (from the CD-Recorder) is on the top. MISO (from the Arduino) is on the bottom.)

![Arduino not processing fast enough](uploads/fd0ebb6a57e694bff42c0f4a6ed74292/too_slow.PNG)

I'm sure there are a number of things I could have done to remedy these issues (I had ordered 20MHz and 24MHz crystals in order to overclock the Arduino), however, I decided to try the method I have stuck with. That is, using a digital pin to output a pulse at the exact moment the '1' is required in the second byte of the three-byte ATIP frame. 

Once the Arduino receives the byte `0x0A` from the SPI, it starts a timer for the exact moment the digital pin needs to be turned on. Once the timer is up, the pin is turned on. Then a set amount of time later, the pin is turned off to stop it 'overwriting' more than the required bit.

So, to sum up, the Arduino listens to the data going between the two chips, and when it detects that the Disc Application Code is being sent, it 'overwrites' the correct parts of the message to make it read to the recipient chip like there is always an 'audio' disc inserted.

In the repository, I have included outputs from the logic analyser. You can download and view them using the Sigrok PulseView software.

**A note on using audio CD-R/RWs after modding** - Audio CD-R/RWs should still work after doing this mod, they do on my CDR760. The arduino will still injdex the 'unrestricted bit', which will already be 1 due to the disc being an audio one, however, as they are in parallel, the arduino is effectively doing nothing. The CDR will still see a 1 for the unrestricted bit and allow the disc to be used. It is not feasable to stop the arduino from injecting a 1 when an audio CD-R/RW is inserted as this happens in real time, in parallel to the normal data transmission. The arduino would have to be able to process the signal from the decoder and since it needs to output a singal _during_ the transmission of the decoder, it will be too late to do anything. You could probably build a _much_ more complex circuit to achieve this (using a buffer to buffer all transmission from the decoder, allowing the microcontroller to react to the output of the decoder) but this is more complicated than I wanted to go and my existing mod works already!