Welcome to the ECE387_Midterm wiki!

This project is designed to use EMG sensor to control LED lights and utilize Arduino IDE to process the signal from the sensor. In order to obtain the change of the signal, we used sketch_190301a.pde to plot the EMG signal wave on the screen. Based on what I know from the plot, I designed a library written with Programming language Cpp so that we can call methods in the library when doing with other project about EMG.

To make Arduino IDE to access the content in the library, we can simply move the .cpp and .h file to the library path of Arduino. Some test examples are presented in files ended with ino.

Regarding how to connect this EMG muscle sensor with Arduino, the site shown below can illustrate clearly. 
https://github.com/AdvancerTechnologies/MyoWare_MuscleSensor/blob/master/Documents/AT-04-001.pdf

Then I will describe my code work in this project as follows.

In .h file, I defined four methods, they are, blink, func, base, light. Among these methods, blink is not actually used in my test example because it was used to be a simplified version of func method. The second method, func, is used to control the analog output of the led pin. The third one, base, is a little bit tricky. It is aimed at cleaning base noise in the muscle sensor signals. The light is the one determine whether we can turn on the led. The consideration includes whether we have obtained the baseline noise value, whether the change of sensor's signal is obvious, and whether the signal is smooth (because sometimes, some points in the signal will change dramatically and I consider them as errors existing in the detecting process.) After I successfully processing the signal from sensor with these four methods, I can control the led with my muscle activities. (I expected PWM could change the lightness of led, but it seems not very obvious.) Also, I can observe the output voltage from monitor which is derived from sensor's output signal.


