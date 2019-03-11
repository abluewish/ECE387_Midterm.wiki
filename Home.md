Welcome to the ECE387_Midterm wiki!

# Introduction
This project is designed to use EMG sensor to control LED lights and utilize Arduino IDE to process the signal from the sensor. In order to obtain the change of the signal, we used sketch_190301a.pde to plot the EMG signal wave on the screen. Based on what I know from the plot, I designed a library written with Programming language Cpp so that we can call methods in the library when doing with other project about EMG.

## library
To make Arduino IDE to access the content in the library, we can simply move the .cpp and .h file to the library path of Arduino. Some test examples are presented in files ended with ino.

## Sensor
Regarding how to connect this EMG muscle sensor with Arduino, the site shown below can illustrate clearly. 
https://github.com/AdvancerTechnologies/MyoWare_MuscleSensor/blob/master/Documents/AT-04-001.pdf


#Procedure
## Description of codes
In .h file, I defined four methods, they are, blink, func, base, light. Among these methods, blink is used in my test example with blink because it is easier to show how led works. The second method, func, is used to control the analog output of the led pin, which is applied in my second test example without blink. The third one, base, is a little bit tricky. It is aimed at cleaning base noise in the muscle sensor signals. The light is the one determine whether we can turn on the led. The consideration includes whether we have obtained the baseline noise value, whether the change of sensor's signal is obvious, and whether the signal is smooth (because sometimes, some points in the signal will change dramatically and I consider them as errors existing in the detecting process.) After I successfully processing the signal from sensor with these four methods, I can control the led with my muscle activities. (I expected PWM could change the lightness of led, but it seems not very obvious.) Also, I can observe the output voltage from monitor which is derived from sensor's output signal.
## Results
In my demo, I run the test example with blink. The times it blinks could represent the strength of muscle activity it detected. For the test example without blink, I used a variable called force in my program. This variable should be a input from the user but since I am not familiar with how user input works in Arduino IDE, this variable have to be changed manually. In the demo, I showed the difference between the cases I defined force=0.9 and force=1.2 (greater "force" is set, larger voltage is needed to turn led). Furthermore, I tested the case when the sensor was on my hand. The result in the middle part of my second demo shows that it works well with my hand, though a little delay exists.

# Improvement
Since I only have a LED as an output, the potential improvement for this project might be using tones or more LED lights. For example, when set the baseline, a button can be used in case that the user want to know when to set baseline.


