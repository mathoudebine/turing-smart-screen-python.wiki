## Common characteristics
- MCU – WCH [CH552T](http://www.wch-ic.com/products/CH552.html) 8-bit E8051 core MCU for 3.5" USB devices  

The USB-C smart screens are detected as serial ports once connected.  
They cannot be seen by the operating system as monitors, but pictures & dynamic content can be displayed on them.  
A [Windows-only software is provided](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Vendor-apps) by the vendor to manage the display.
The vendor app allows creating themes to display your computer sensors on the screen, but does not offer a simple way to display custom pictures or text.  

Here are the supported smart screen models for this project:
* [**Turing Smart Screen 3.5"**](#turing-smart-screen-35)
* [**Turing Smart Screen 5"**](#turing-smart-screen-5)
* [**Turing Smart Screen 8.8"**](#turing-smart-screen-88)
* [**Turing Smart Screen 2.1" (round)**](#turing-smart-screen-21-round)
* [**XuanFang 3.5" (rev. B & flagship)**](#xuanfang-35-rev-b--flagship)
* [**_"UsbPCMonitor"_ 3.5" & 5"**](#usbpcmonitor-35--5)
* [**Kipye Qiye Smart Display 3.5"**](#kipye-qiye-smart-display-35)

## Turing Smart Screen 3.5"
This is the official smart screen made by Turing.  
It is sometimes incorrectly labeled as "revision A" by resellers.  
There is 2 USB-C ports.  
The mention "Turing Smart Screen" is visible in English and Chinese when there is no backplate.  
It is originally provided with [[UsbMonitor.exe software|Vendor-apps#35-version]] for Windows.  
Serial ID: USB35INCHIPS / USB35INCHIPSV2

### Without backplate
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionA.webp" width="700"/></img>

### With backplate
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionAWithBackplate.jpg" width="700"/></img>

### With separate mainboard
Note: for this version you may need to disable `self.lcd.Reset()` in `def initialize_display(self):` from `library/display.py`  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionASeparateMainboard.jpg" width="300"/></img>

## Turing Smart Screen 5"
This 5" model made by Turing is supported by this project
There is a SD card slot, and 1 or 2 USB-C ports.  
There may also be a MX-1.25 connector for motherboard USB connection.  
Model is available in black or white casing.  
It is originally provided with [[UsbMonitorL.exe software|Vendor-apps#5-version]] for Windows.  

This model can do a lot more than the 3.5" display: video background, SD card storage...  
For now, only basic functions are supported by this project, like for the 3.5" version.  

![image](https://github.com/mathoudebine/turing-smart-screen-python/assets/38615348/5c1fbd4f-9bc8-491d-84b0-bf3ffa65b1b1)

## Turing Smart Screen 8.8"
This 8.8" model made by Turing is supported by this project
There is a SD card slot, and 1 or 2 USB-C ports.  
There may also be a MX-1.25 connector for motherboard USB connection.  
Model is available in black or white casing.  
It is originally provided with [[UsbMonitorS.exe software|Vendor-apps#88-version]] for Windows.  

This model can do a lot more than the 3.5" display: video background, SD card storage...  
For now, only basic functions are supported by this project, like for the 3.5" version.  

![image](https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/refs/heads/main/res/docs/turing8inch.webp)

## Turing Smart Screen 2.1" (round)
This 2.1" round model made by Turing is supported by this project
It has only a pin connector for motherboard USB connection.  
Model is available in black or white casing.  
It is originally provided with [[UsbMonitorR.exe software|Vendor-apps#21-round-version]] for Windows.  

This model can do a lot more than the 3.5" display: video background, SD card storage...  
For now, only basic functions are supported by this project, like for the 3.5" version.  

<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/refs/heads/main/res/docs/turing2inch.webp" width="500"/></img>

## XuanFang 3.5" (rev. B & flagship)
This screen has no official name but is commonly named "XuanFang" smart screen.  
It is usually labeled "revision B" or "revision flagship" by resellers.  
There are 2 USB-C ports but they are located on different sides of the product.  
There is also a JST ZH connector for motherboard USB connection.  
It is originally provided with [[ExtendScreen.exe software|Vendor-apps#xuanfang-screen-version-b--flagship---vendor-app]] for Windows.  

### Revision B
It has no backplate on the rear side, and some electronic components are directly available.  
The rear side has the mention "Q002_V2.0" written.  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionB.jpg" width="700"/></img>

### Revision flagship
Rev. "flagship" is the same hardware and protocol as rev. B.  
This product offers a backplate with screws covering the rear side electronics.  
The backplate is lit on the sides by RGB LEDs that can be color-controlled.  
<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/VersionFlagship.jpg" width="700"/>

## _"UsbPCMonitor"_ 3.5" & 5"
No model or brand name indicated on the box or the product.  
The product are visually similar to Turing 3.5" & 5" models (see above).  
The 5" version has 2 USB-C connectors on the sides, and no SD card reader unlike the Turing one.  

<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/UsbPCMonitor_5inch.webp" width="700"/></img>

The only difference is that they are controlled by a proprietary Windows software named [[UsbPCMonitor.exe|Vendor-apps#usbpcmonitor---vendor-app]]  

<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/UsbPCMonitor.jpg" width="1000"/>

## Kipye Qiye Smart Display 3.5"
The Qiye 3.5" smart display is made by the Kipye company  
It is shipped in a box labeled "奇叶智显 Qi Ye Zhi Xian" which means "Qiye Smart Display"  
The product name "奇叶智显" is also engraved on top of the display front bezel.  
The screen has 2 USB-C ports: one on the top side and one recessed on the backplate.  
It is originally provided with a [[Windows software 奇叶KIPYE-English.zip|Vendor-apps#kipye-qiye---vendor-app]] , the binary file is named `奇叶智显.exe` or `ãµÊÂÍÃ¤È.exe`.

<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/kipye-qiye-35.webp" width="700"/>