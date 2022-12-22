## Common characteristics
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/smart-screen-3.webp" width="500"/>

- MCU – WCH [CH552T](http://www.wch-ic.com/products/CH552.html) 8-bit E8051 core MCU for USB devices  

The 3.5" USB-C smart screens show as a serial port once connected.  
They cannot be seen by the operating system as monitors but pictures & dynamic content can be displayed on them.  
A [Windows-only software is provided](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Vendor-apps) by the vendor to manage the display.
The vendor app allows creating themes to display your computer sensors on the screen, but does not offer a simple way to display custom pictures or text.  

Here are the 3.5" smart screen models supported by this project:

## Turing Smart Screen
This is the official smart screen made by Turing.  
It is sometimes incorrectly labeled as "revision A" by resellers.
There is 2 USB-C ports.  
The mention "Turing Smart Screen" is visible in English and Chinese when there is no backplate.  
It is originally provided with [[UsbMonitor.exe software|Vendor-apps#version-a---vendor-app]] for Windows.  
Serial ID: USB35INCHIPS / USB35INCHIPSV2

### Rear view without backplate
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionA.webp" width="700"/></img>

### Rear view with backplate
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionAWithBackplate.jpg" width="700"/></img>

### With separate mainboard
Note: for this version you may need to disable `self.lcd.Reset()` in `def initialize_display(self):` from `library/display.py`  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionASeparateMainboard.jpg" width="300"/></img>

## XuanFang (rev. B & flagship)
This screen has no official name but is commonly named "XuanFang" smart screen.  
It is generally labeled "revision B" or "revision flagship" by resellers.   
There are 2 USB-C ports but they are located on different sides of the product. 
It is originally provided with [[ExtendScreen.exe software|Vendor-apps#version-b--flagship---vendor-app]] for Windows.  

### XuanFang "rev. B"  
It has no backplate on the rear side, and some electronic components are directly available.  
The rear side has the mention "Q002_V2.0" written.  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionB.jpg" width="700"/></img>

### XuanFang "rev. flagship"
Rev. "flagship" is the same hardware and protocol as rev. B.  
This product offers a backplate with screws covering the rear side electronics.  
The backplate is lit on the sides by RGB LEDs that can be color-controlled.  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionFlagship.jpg" width="700"/>