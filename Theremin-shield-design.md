Cora Z7 available pins
----------------------

2 PMod connectors - used directly to connect audio PMods

Arduino/Chipkit shield connector:

![Cora Z7](https://fpga-theremin.github.io/theremin/images/construction/cora-shield.png)

Requirements for shield
-----------------------

* Connects to CoraZ7 or compatible board via Arduino/chipkit shield connector
* Compatible with other Diligent FPGA boards with Arduino/chipkit connector
* Two Theremin Oscillator connectors (Vcc, GND, OSCout)
* LCD Screen + Touch connector - for Waveshare display
* Connector with 4 analog in (ADC) inputs for front panel pots (half-pmod form factor)
* Connector with 8 analog in (ADC) inputs for rear panel (e.g. for pedals/buttons) - PMod compatible
* Connector with 8 digital i/o lines in PMod form factor and 10K Ohm pull-ups, e.g. to support 2 encoders, 1 button, 1 LED.

LCD connector
-------------

Waveshare LCD uses 40-pin connector.

24bit RGB is overkill, and there are not enough free pins on Arduino/chipkit connector.
Let's use RGB 4-4-4 (12 bits) instead of RGB 8-8-8 (24 bits). Lower half of color component may be populated with the same value as higher half.


PCB
---

![Cora Z7](https://fpga-theremin.github.io/theremin/images/construction/cora_z7_theremin_shield_pcb_photo.jpg)

This design is [shared on DirtyPCBs](http://dirtypcbs.com/store/designer/details/Buggins/6144/digital-theremin-cora-z7-shield) site.

NOTE: Core Z7 unsoldered connector routed on this PCB is actually useless since it shares pins from Arduino/ChipKit connector.
