# Caliper Keyboard - Digital Caliper Data Over Bluetooth

This project's goal is to provide a remote interface to the various cheap Digital Calipers: below is a photo of one such product.  
This project's firmware is being developed on Zephyr Version 3.5.99 (updated Oct 29, 2023).
The Nordic nRF52 series Development Kits are the target hardware platform: PCA10056 (nRF52840).
This board is used for early development; there will be new board specifically designed to be affixed to the back of a caliper.
This new board is named **nrf52840_caliper**.


![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/caliper_product_package.jpg)

## Theory of Operation
The Caliper Keyboard architecture can be broken into several subsystems.
* **Basic Bluetooth Low-Energy (BLE) functions:** Advertising, Establish Connection and Security to remote Host.
* **Keyboard Emulation over Bluetooth functionality:** Use of HID Over GATT (HOG) to provide keyboard emulation via BLE.
* **Caliper Interface:** Responding to and decoding the Caliper incoming frames.
* **Snapshot Button Handling:** Handle button presses and initiate "snapshot" event sequences.
* **Event Management:** Receive button events, gather caliper value, build string and send string as keyboard input host.
* **Watchdog:** Insures any critical errors are detected and reset/restart system.

![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/caliper_keyboard_overview.png)

Each of these subsystem will be discussed in detail next.

### Zephyr RTOS
The Zephyr RTOS receives control at POR, and calls all statically-defined thread instances.   
There are three threads in caliper_keyboard:
* **main_thread** -- general caliper_keyboard firmware initialization.
* **caliper_backend** -- backend interrupt processing for reading caliper data.
* **ble_base_thread** -- BLE-specific initialization and battery Level monitoring and notifications.

### Bluetooth Low-Energy (BLE)
This module begins during system initialization. An advertisement/scan packet is constructed and activated, thus announcing the   availability of "**Caliper Keyboard**". The caliper_keyboard BLE base continues to advertise until a remote host initiates a Connect sequence. To initiate a connection to caliper_keyboard, open the remote host's Bluetooth setting applet and select "**Caliper Keyboard**".  This connect sequence will exchange run-time parameters between the host and caliper_keyboard, including security options.
During this connect sequence, caliper_keyboard declares itself as a HOG (HID Over GATT) device, e.g. a keyboard emulation. At this point the caliper_keyboard BLE session continue in a ready state, waiting for a "**Snapshot**" button-press event.

### Keyboard (HOG - HID Over GATT)
The HOG keyboard module receive the "**Snapshot**" event from the Button subsystem. It calls the caliper subsystem to read the binary value from the next available caliper data frame. With the returned binary value, the keyboard creates and formats a character string. The next steps are to serialize the characters in the string over the BLE notification attribute (CCC). Each character in the string must be translated into a HID-specific key-press encoding, followed by a key-release encoding, and then wait for that two-part key sequence to complete before processing the next character in the string. This mechanism is necessary to prevent the limited transmit buffers in the Zephyr BLE subsystem from being overrun.

### Framer
Upon a Snapshot event, the Framer will detect the caliper's interframe gap, so to insure the Caliper function will start decoding on a 
at the start of a frame, and not in the middle of a frame.
The Framer process is running at a low priority, thereby allowing the Bluetooth process to gain control (interrupt) when it needs to.
It will trigger the Caliper function when it successfully finds a interframe gap or a timeout expires (~1s).  

**NOTE:** The Caliper function, below, will run with interrupts turned off, so as to insure proper decoding of the bits coming in from the caliper device.

### Caliper
The Caliper module has three component functions: Initialization, Interrupt and Backend Processing, and Read-Data  .  
The Initialization function instantiated the hardware I/O pins used by caliper_keyboard: **CLOCK** and **DATA**.
These pins are defined in a custom *.overlay file, and made available to the firmware though the Zephyr system Device Tree Structure (DTS). 
(**NOTE:** A third pin, **TEST**, has been defined, for testing with logic-analyzer: normally it's unused/undefined.) 
The final step in Initialization is to define the **CLOCK** pin as an interrupt source, along with its interrupt handler routine.  

When requested to read the caliper, the _caliper_read_value_ function enables interrupts from the **CLOCK** pin: the falling edge of the start of the next data frame will generate an interrupt. The interrupt routine will then signal the _caliper_backend_ thread's semaphore to wake and process the remainder of the data frame.  This is necessary to allow other Zephyr systems to not be starved for CPU resources. In particular the Bluetooth subsystem seems to particularly sensitive. The _caliper_read_value_ function then waits on the _caliper_read_done_sem_ semaphore, which will triggered by the _caliper_backend_ upon completing the value processing. 

The _caliper_backend_ processing consists of a 24-iteration loop, which polls the **CLOCK** pin to detect a falling-edge (High-to-Low) logic level change. This falling-edge condition indicates that **DATA** pin should be read for a single bit value.  The full 24-cycles will accumulate all the bits as they are read, forming a 24-bit **Frame**, which is held in a 32-bit integer.  The first 16-bits are the caliper data value as a signed short, while the 21-bit indicates the sign (+/-) of the value. Oddly, the other bits in the frame are undefined/unused.

There is another oddity in the way the standard-in-effect (Imperial/inch or Metric/mm) is indicated. The final state of the **DATA** line after the **CLOCK** has stopped indicates the standard in uses. In other words, the standard is determined, out-of-frame, by sampling the **DATA** line after a 280 micro-second delay. If the **DATA** line is High, then the standard Metric indicated, but if the **DATA** is Low, Imperial is indicated.

**Note:** The **CLOCK** line appears in logic analyzer as as 24-bit frame divided into six 4-bit (nibble) subframes.  
**Note:** The first three bits of the 16-bit caliper value are ignored, as they are jitter in the sensor of the caliper. 

![here](https://github.com/foldedtoad/caliper_keyboard/blob/master/images/caliper_frame.png)    
Above is a example of a frame which has been decoded (in red).  
**Note:** The "divide by 2" is a magic number: it just works.


### Button
The Button module defines the momentary-type, push-button switch(es) and handles processing their input. When the Snapshot button is press ("BUTTON 1" on the Nordic boards), then a Button event is send to the Event Manager subsystem. Note that switch-debounce is handled by the Zephyr RTOS switch driver.

### Event Management
The Event Manager module handles routing of events to subscribers.  The current types of events are listed below.  

 * Snapshot -- Initiate reading the caliper device and sending results over Bluetooth to host.
 * Caliper-On/OFF -- Indicating caliper device is powered ON or OFF.
 * Bluetooth-Connected/Disconnected -- Indicating the remote host is connected or disconnected.

**NOTE:** The Event Manager module also formats the Snapshot resultant value into a character string.
  
## Other Subsystems

### Shell  
The shell module provides a remote terminal interface to retrieve information and set parameters for the Caliper system.  
Any reasonable terminal emulation may be used.  Minicom was primarily used for development on Ubuntu: 115200 8N1.  A USB-to-Serial adapter should be used to connect the host PC system.  On the PCA10056 board, the header labeled P24 has the TX/RX/GND pins.

* TX  --> P0.24
* RX  --> P0.25
* GND --> GND
  

### The Caliper Console Commands
There are quite a few commands available via the shell, but only the Caliper commands will be described here.  
See the Zephyr documentation for details the Zephy-provided commands.  

The general format for Caliper shell commands is shown below.

```
    uart:~$ caliper <subcommand>
```

An example is shown below
```
    uart:~$ caliper info
    ** Welcome to Caliper Keyboard
    ** Built on Oct 29 2023 at 20:20:04
    ** Board 'nrf52840_caliper'
    ** Caliper OFF
    ** BLE connected: no
    ** Battery level: inactive
    ** Parameters --
    **   [line_end] NEWLINE
    **   [standard] INCLUDE
```

The current Caliper subcommands are listed below.  

* **line_end**: Newline (\n\0) or ASCIIz (\0)  
* **standard**: include standard (mm or inch literal) or exclude appended to value data.
* **info**: Lists several pieces of information about the Caliper build and state.
* **snap**: Initiate a snapshot event via the console.

### Buzzer
The Buzzer module provides audible feedback to various Caliper events.  
Below is a list of sounds (tones) and their meaning.

* **short-short-long** -- Startup tones.  
* **short** -- Data was successful sent to the host.
* **short-long** -- Caliper device powered off.
* **short-short-long** -- No Bluetooth connection.

### Watchdog 
Detects any system hung state and reboot system. Interestingly, the remote user is often unaware of this situation. Is this good, bad or ugly?

   
## Various Caliper Interface Protocols
There are three variations of caliper interface protocols;
* Cheap calipers, mostly from China, which support the latest protocol: one "Relative" measurement in a 24+1-bit frames.
* "Absolute + Relative" measurement calipers, two 24-bit measurements in one frame. 
* Mitutoyo-type calipers use a completely different protocol, which is beyond the scope of this project.

## Some Factoids

* While it may seem strange that calipers would be made from carbon fiber (plastic), there is a reasonable reason for this: Plastic doesn't scratch delicate surfaces. These plastic calipers are use by jewelry makers, museum curators, and medical personal.
