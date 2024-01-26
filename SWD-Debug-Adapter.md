This page describes an adapter for the SWD-based debugging.  

# Parts Required
* 10x2-pin right-angle 0.10" pitch ribbon cable type IDC header. [example](https://www.digikey.com/en/products/detail/samtec-inc/TSW-110-08-G-D-RA/1101714).
* 8x1-pin straight 0.10" pitch IDC header.
* 8x1-Housings-Receptacle, 1.25mm connector [example](https://www.digikey.com/en/products/detail/molex/0510210800/242848?s=N4IgTCBcDaIO4FsCMB2MA2AtAOwCYgF0BfIA).
* Socket pins for above housing [example](https://www.digikey.com/en/products/detail/molex/0500798000/467822?s=N4IgTCBcDaIO4FsCMSAsYDGAXAtAOwBMQBdAXyA).
* About 8" (20cm) of 30-gauge 8-strand flat cable.
* About one foot (33cm) of 28-gauge 20-strand flat cable.
* PCB perf-board, 0.10" pitch, with at least 20 holes on one edge.  One with 20x15 holes would be sufficient.
* Fine wire - 30 gauge "wire-wrap" wire,
* Wire wrap tool [example](https://www.digikey.com/en/products/detail/jonard-tools/WSU-30M/5986)
* Crimping tool - small gauges [example](https://www.amazon.com/IWISS-IWS-3220M-Connector-0-03-0-52mm%C2%B2-Ratcheting/dp/B078WPT5M1).


**NOTE** Wire wrapping is used as it allows for easy corrections during prototyping and one-off building. Once the wiring has been verified as correctly working (e.g. SWD debugging can be conducted), then the wires may optionally be soldered.  


# Building the SWD-to-Caliper Adapter
The Caliper board has an 8-pin connector on the bottom edge as can be seen on the left side of the photo below.  

![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/debug_adapter_1.jpg)  

This description will using a Segger JLink adapter which has a 10x2-pin JTAG/SWD header as shown below.  
![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/SWD_pinout.svg)

The four SWD-related wires needed are as follows:

* **SWDCLK** SWD Clock -->  Pin 9
* **SWDIO**  SWD DIO -->  Pin 7
* **VTref**  VT Ref voltage -->  Pin 1  (3.3v)
* **GND**    GND -->  Pins[4,6,8,10,12,14,16,18] are all Ground, just pick one to solder to.  


![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/debug_adapter_3.JPG)  

![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/debug_adapter_2.jpg)  