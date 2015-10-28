# First assignment: getting a LED to light.
The LED should really be connected in series with a resistor to protect the LED, but I don't have one, so I just connected the anode to pin 18 and the cathode to ground. (Remember that current, by definition, only flows one way through a diode. Connect the longest connector, the anode, to plus).

There are lots of tutorials available showing basic python code for setting up and controlling the GPIO-pins. However, I have wrapped these in some basic object orientation to make the code a bit nicer to work with. Using the pi-library in this project, you can control a LED like this:

    import pi
    import time
    
    led = pi.DigitalOutput(18)
    
    led.on()
    time.sleep(3)
    led.off()