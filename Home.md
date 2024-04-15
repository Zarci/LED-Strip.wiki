# ledstrip Library: WS2812B
---
## Blake Rile
---

## Overview

The ledstrip library is a wrapper for [light_ws2812](https://github.com/cpldcpu/light_ws2812), exposing useful color matrix functions written in C.
 - I've also built some examples using this library so you can easily integrate it into your project.

## How it works.

This library abstracts the complexities from the [light_ws2812](https://github.com/cpldcpu/light_ws2812) library, which uses a one-wire protocol called NZR.
As data is sent down the chain/line of LEDs, each WS2812B grabs the first 24 bits it sees, corresponding to the 3, 8-bit color values, and closes its data ingestion latch, passing on the rest of the data to the next chip repeating until it reaches the end of the line. 

The chip determines a 0 if it reads a .4us pulse and a 1 if it reads a .8us pulse with a total period of 150ns.
## Circuit Setup

Connect GND and Vcc to the GND pin and the +5v Pin on the Arduino UNO. By default, the code is set for data on Arduino pin 8, but this can be changed later in this wiki.

<img width="828" alt="image" src="https://github.com/Zarci/LED-Strip/assets/26750211/3a0ef998-0310-4bc1-9b37-072b32d75102">

### Power

You can estimate that each LED at max Brightness will consume ~60mA.

This means the most I was able to run off of one Arduino UNO via USB was ~50 Pixels for a total of 3 Amps.

Depending on your application, you may need to upgrade the power supply. Ex. Outlet -> Barrel plug (8 Amp, +5v DC)

---

## Setup

- Use the provided main.c template found [here](https://github.com/Zarci/LED-Strip/blob/main/PlatformIO/src/main.c) to get started.
         - It is perfect for designing your own effects, as seen in examples
- Edit the ledstrip_settings.h file with the pin and port number that you are using on your Arduino found [here](https://github.com/Zarci/LED-Strip/blob/main/PlatformIO/lib/LED_Strip/ledstrip_settings.h) and below.

```C
// Set the pin and port for the led strip's data line (in my case this is the green wire)
// This example is set to arduino pin 8

#define LED_SIGNAL_PORT B
#define LED_SIGNAL_PIN  0 

```

### PlatformIO (recommended) 

1. Install PlatformIO; directions can be found [here](https://github.com/Zarci/LED-Strip/blob/main/Ece484_platformio.pdf)

```git clone https://github.com/Zarci/LED-Strip.git```

```cd  PlatformIO/ ```

2. Copy one of the examples found [here](https://github.com/Zarci/LED-Strip/tree/main/PlatformIO/test/Examples) into main.c

3. Upload and go!

### AVR Tool Chain

1. Install the classes AVR Tool Chain

```git clone https://github.com/Zarci/LED-Strip.git```

```cd  AVR_ToolChain/ ```

3. Copy one of the examples found [here](https://github.com/Zarci/LED-Strip/tree/main/PlatformIO/test/Examples) into main.c

```python compile_script.py 4 [COM_Port]```

4. It should upload, and the LEDs should turn on!

---
### Defined functions
- begin(struct led_strip *strip, int number_pixels, int nType);
    * Initializes the data structure and allocates space on the flash ram for the dynamic led array.
    * The nType for this should be set to "LED_TYPE_WS2812_RGB"
- show(struct led_strip *strip);
    * Sends the entire led "state" or color array to the WS2812 chip
- setPixelColor(struct led_strip *strip, int num, uint8_t red, uint8_t green, uint8_t blue);
    * Edits the cRGB struct and changes the color of a specific pixel.
- fill(struct led_strip *strip, uint8_t red, uint8_t green, uint8_t blue);
    * Uses setPixelColor to fill the length of the LED strip.
- setBrightness(struct led_strip *strip, uint8_t brightness);
    * Modifies the led array by increasing/decreasing the RGB values equally.
- clear(struct led_strip *strip);
    * Fill is used to turn off all the LEDs.

### led_strip Data Structure
- int length;             // Number of LEDs
- int type;               // LED type (e.g., LED_TYPE_WS2812_RGB)
- struct cRGB *leds;      // Array of LED colors

### Important Development Information

 - Each time you change the "state" of the LEDs, run the ```show(...)``` command to have it take effect on the LEDs.



---

## Demo Videos
### alternating.c
[alternating.c](https://youtube.com/shorts/uHmifDYQ45A?feature=shared)

### Rainbow.c
[Rainbow.c](https://youtube.com/shorts/1I65b9L863g?feature=shared)

### RGB.c
[RGB.c](https://youtube.com/shorts/-Ujk_FAPxeo?feature=shared)