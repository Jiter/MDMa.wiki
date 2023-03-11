# OLED Display

## Required Libs
You need these frozen into your circuitpython or in a lib folder at the root of your drive.

[Adafruit_CircuitPython_DisplayIO_SSD1306](https://github.com/adafruit/Adafruit_CircuitPython_DisplayIO_SSD1306)  
[Adafruit_CircuitPython_Display_Text](https://github.com/adafruit/Adafruit_CircuitPython_Display_Text)  
[Download .mpy versions from here](https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases/)

## Changes needed:

Add in main.py:

`keyboard.SCL = board.SCL`  
`keyboard.SDA = board.SDA`
