## Here is things differents solutions I tried

## Spacers :

### Solution 1 : Using aluminium pipe as spacer
I tried to use 6mm aluminum pipes as spacer for hidding threaded rod in crystal chamber.
I cut 3 pieces of pipe of 30mmm and place it between 3mm MDF, but it's realy difficult with a metal saw to cut perfectly clean pieces of aluminum. So, pipeswere not well aligned with others parts. It could be a solution considering other tools for cutting pipes.

### solution 2 : using 3mm male/female screw spacer
I found 3mm male/female screw spacer, so i tried to buy couple more of them. But I realised that M3 screw spacer seem to have different thread types (see photo below). So this solution is suspended for now.

### solution 3 : creating custom spacer with MDF
This solution seems more logical, in order to have a final result without many different type of materials.
custom 3mm & 6mm spacer are currently in conception phase. 


## Crystal Chamber:

Like many custom lightsaber, crystal chambers have illuminated crystal kyber. Custom crystal chambers contains one or two crystals. I choose to have only one crystal inside of Mine. For the crystal I buy a quartz stone that a break in pieces and I have selected three pieces as potential crystal for my lightsaber.
todo picture.

Now how to diffuse light inside the quartz ?

### Solution 1 : using 1w (or w3) leds (R,G,B,GND) 4 wires
* one top & one down of the crystal : That the solution I wanted to go first. Why two leds ? because only one a the bottom (or one at the top) did not diffused light in all the stone, so putting led at top and bottom could be a solution for uniform light diffusion. I also take lot of space to put two RGB led with heatsink (maybe think about removing it).

* one at the back : This is the soltution i'm going througt because it get better light diffusion with one LED and we are not seeing directly the led (better for eyes).

**advantages**: 
* 1w or 3w leds are powerfull 

**cons** : 
* it need at least 4 wires (three to connected to the main board plus GND)
* specific voltage, so we need resistors.
* modify voltage in ouput of gpios for animations etc. (to check)
* consumption

### Solution 2 : 1 bit LED (5V, GND, in) 3 wires
using a 1bit led (one led at back fo the crystal) may be easer for light animation using adafruit neopixel library

**advantages**: 
* only three wires (5V, GND, in)
* VCC and signal are 5 volts, so it's standard (or just using level shifter with a nodemcu for 3.3v to 5v)
* Neopixel Adafruit library can be used for animations
* consumption 
* 1bit RBG led have a IN and a OUT. OUT can be used to connect the 8 RGB led circle at the top

**cons** : 
* less powerfull led ?  