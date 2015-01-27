Welcome to the YALO-PureArduino wiki!

YALO stands for Yet Another Light Organ, base essentially on an arduino (nano in my case), platform.

The purpose is to decompose an audio signal, then smartly display the result on a led strip, translating music into light effect.

* Audio capture is realized via an electret module, this sparkfun item is working pretty fine : https://www.adafruit.com/products/1713. But this should work too with any correct chinese low cost product. A bit of filtering is done between the electret output and the arduino input.
* Audio signal decomposition is done via the excellent FHT library from openmusiclab : http://wiki.openmusiclabs.com/wiki/ArduinoFHT (the beta one, version 2.1).
* Led strip management is done with the wonderfull fastled.io library : http://fastled.io. This was formerly known as FastSPI_LED, then FastSPI_LED2.
* I've used a 50 led WS2811 ledstrip for my project, but thank's to the fastled.io lib, this should work with almost any led strip.
* Eventually, code is compiled with the official Arduino IDE, on a (really) low cost copy of an arduino nano.

My work is (mainly) based on two great project :
- The Andrew Tuline demo here : https://github.com/atuline/FastLED-Demos/tree/master/fht_log (you can view the result here: https://www.youtube.com/watch?v=IxiNQLhQbRM).
You really should look at his website : tuline.com.
- The mathfarmer's project : http://projects.mathfarmer.com/home/12-band-color-organ-rgb-led, based on arduino and processing. 
https://github.com/mathfarmer (you can view the result here : https://www.youtube.com/watch?v=E5r9btOSS_o).

The idea was to get something as precise as the mathfarmer implementation, but relying only on an arduino platform.




