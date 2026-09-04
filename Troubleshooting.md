## [All OS] System monitor does not start: smart screen stay blank

Try to get error logs from the program: 
* if you run the program from a command-line, errors from the Python interpreter will be printed in the same window
* if you run the program automatically at boot (e.g. from the Task Scheduler) or from the configuration wizard, you can find logs in the `log.log` file from the project main folder

When you have located your error from the logs, search it on this page or in the [existing issues](https://github.com/mathoudebine/turing-smart-screen-python/issues?q=is%3Aopen+is%3Aissue+label%3Abug)

## [All OS] My CPU/GPU/other hardware is not displayed / some data are missing

Computer hardware support for system monitor depends on the HW manufacturer and the OS.  
Check [this compatibility page](https://github.com/mathoudebine/turing-smart-screen-python/wiki/System-monitor-%3A-hardware-support) to see if your hardware should be supported or not.  

**For Windows users**: please run the program as Administrator to use `LibreHardwareMonitor` integration to get sensors data.
If some data are still missing, run `turing-smart-screen-python/external/LibreHardwareMonitor/test_librehardwaremonitor.py` and copy the output to a [new GitHub issue](https://github.com/mathoudebine/turing-smart-screen-python/issues/new/choose).

**For missing GPU data:** a common mistake in `theme.yaml` files is to have a refresh `INTERVAL` for all GPU sensors like that:
```yaml
# Wrong example:
  GPU:
    PERCENTAGE:
      INTERVAL: 5
[...]
    TEMPERATURE:
      INTERVAL: 5
[...]
```
This is a mistake: unlike CPU sensors, the `INTERVAL` for GPU sensors is common to all sensors.
This error is found a lot on community themes, because older versions of System Monitor were more permissive.

Fix the `theme.yaml` file like this:
```yaml
# Correct example:
  GPU:
    INTERVAL: 5
    PERCENTAGE:
[...]
    TEMPERATURE:
[...]
```

## [Linux] Cannot open serial port: permission error
- **Symptoms**: When running the program the following error appears:  
`[Errno 13] Permission denied: '/dev/ttyACM0'`  
- **Cause**: your user does not have permanent access to TTY devices created by your system  
- **Fix**: adding your user to the group `dialout`, on Ubuntu & Debian the command is `sudo usermod -a -G dialout $USER`  
On ArchLinux the group is `uucp`, the command is `sudo usermod -a -G uucp $USER`

## [Windows] Cannot load LibreHardwareMonitor.dll: loadFromRemoteSources
- **Symptoms**: When running program on Windows, the following error appears at launch:
```
System.NotSupportedException: An attempt was made to load an assembly from a network location 
which would have caused the assembly to be sandboxed in previous versions of the .NET Framework.
This release of the .NET Framework does not enable CAS policy by default, so this load may be
dangerous. If this load is not intended to sandbox the assembly, please enable the
loadFromRemoteSources switch.
```
- **Cause**: Since .Net Framework 4.0, the ability to run code in assemblies loaded from a remote source is disabled by default. See https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/runtime/loadfromremotesources-element#remarks
- **Fix**: go to the `external/LibreHardwareMonitor` folder of this project, then for each of the two `.dll` files do a right-click > Properties > click (or check) `Unblock`  
![image](https://github.com/mathoudebine/turing-smart-screen-python/assets/38615348/140a32a4-f5b8-45bb-be6e-107795eac1c7)

If you do not have the `Unblock` option you can also do it using Powershell: open a Powershell command-line into the `external/LibreHardwareMonitor` folder and run:  
``` powershell
dir *.dll | Unblock-File
```
If this does not solve the issue, find the path of your `python.exe` / `pythonw.exe` program using the command `where python.exe` / `where pythonw.exe` and create in the same folder `python.exe.config` and `pythonw.exe.config` text files with both the following content:
``` xml
<configuration>  
   <runtime>  
      <loadFromRemoteSources enabled="true"/>  
   </runtime>  
</configuration>  
```

## [Windows] Running `python.exe` opens the Microsoft Store
- **Symptoms**: Running `python.exe` from a command line opens the Microsoft Store instead of actually running a Python shell.
- **Cause**: Python has been installed from official website, not from Microsoft Store
- **Fix**: Use `py.exe` instead, or disable `python.exe` & `python3.exe` App Execution Aliases : [Windows 10](https://www.trishtech.com/2021/08/fix-python-command-launches-microsoft-store-in-windows-10/) or [Windows 11](https://www.elevenforum.com/t/turn-on-or-off-app-execution-aliases-in-windows-11.2681/)

## [Linux] "No supported GPU found" with an AMD GPU and Python > 3.11
- **Symptoms**: System monitor displays "No supported GPU found" with an AMD GPU, and no GPU stats are displayed on the screen
- **Cause**: For Python > 3.11, the `pyamdgpuinfo` library isn't available as pre-built Wheel package in Pip repositories.
- **Fix**: Install some packages manually from your OS package manager: you need `python3-dev`/`python3-devel` and `libdrm-dev`/`libdrm-devel`, then install `Cython` and `pyamdgpuinfo` manually with Pip:
``` bash
python3 -m pip install Cython
python3 -m pip install pyamdgpuinfo
```

## [All OS] Tkinter dependency not installed
- **Symptoms**: Error message `[ERROR] Tkinter dependency not installed.` displayed when running `configure.py` or Theme Editor
- **Cause**: Python Tkinter module is not installed on your system. The Tkinter module is used to display graphical elements like windows, buttons...
- **Fix**: Because Tkinter has OS-specific code, it cannot be installed from Pip. It must be installed from your OS:
    * **For Windows:** During Python3 installation you must have `tcl/tk` option checked:  
    ![image](https://github.com/mathoudebine/turing-smart-screen-python/assets/38615348/3f7ec074-8ba9-4d96-b4e6-346bdf128593)
    * **For macOS:** if you installed Python from Homebrew: `brew install python-tk`
    * **For Linux Debian:** `sudo apt install python3-tk python3-pil.imagetk`
    * **For Linux Fedora:** `sudo dnf install python3-tkinter python3-pillow-tk`
    * **For Arch Linux / Manjaro**: install `tk` and `python-pillow` packages with `pacman`
    * **For other OS:** search the web for `install python3 tkinter for (your OS)`

## [Linux] No tray icon in GNOME desktop environment
- **Symptoms**: on GNOME desktop environment, when System Monitor is launched there is no tray icon displayed in the notification area
- **Cause**: [Newer versions of GNOME desktop do not support legacy tray icons by default](https://bugzilla.gnome.org/show_bug.cgi?id=785956).
- **Fix**: Install the ["AppIndicator and KStatusNotifierItem Support" extension](https://extensions.gnome.org/extension/615/appindicator-support/)

## [Raspberry Pi Zero / 1 / 2 / 3] Display refresh is too slow
- **Symptoms**: with a RPi 0/1/2/3, displaying a full background image takes ~30s instead of ~2s
- **Cause**: [USB support on Raspberry Pi models that use BCM2835/6/7 differs from the level of support found on PC hardware.](https://forums.raspberrypi.com/viewtopic.php?t=53832) On these machines the USB bus speed should be forced to USB1.1 because smart screens usually embed a USB1.1 controller.
- **Fix**: Add a new line `dwc_otg.speed=1` to the `/boot/cmdline.txt` text file and reboot.
- **Limitations**: Ethernet will be much slower with this option enabled (~7 Mbit/s)

## [All platforms] Part of old value still displayed after refresh ("ghosting")
<img src="https://github.com/mathoudebine/turing-smart-screen-python/assets/38615348/212f8510-df08-4303-b397-5a8eea4094c3" width="50%" height="50%"/>
  
- **Symptoms**: after the value has been refreshed, if the size of the displayed string has changed, part of the previous value is still displayed
- **Cause**: for System Monitor older releases or when using this project in your own code, when displaying a new value, the old one is not erased before. If your new value is shorter in size than the previous one, then it will not completely erase it.
- **Fix**: There are several ways to fix this issue:
  * **update to the latest System Monitor release where this bug has been fixed by [#1070](https://github.com/mathoudebine/turing-smart-screen-python/pull/1070)**
  * use a monospaced font: this should work for all the default sensors, but you may stil see ghosting on date/time or customs sensors
  * define a fixed `WIDTH` in the theme for the sensor. The `WIDTH` in pixels must be enough to cover the maximum number of characters for the sensor e.g. for CPU percentage the WIDTH must be enough for 4 characters: `100%`. When in doubt, the bigger the width the better (but be careful not to cover other sensors). This fix works for all the sensors and all the fonts but needs more work. With a fixed width, you can also play with anchors to control the position of your text e.g. `ANCHOR: mm` text is centered horizontally & vertically in the middle of the field.

![image](https://github.com/user-attachments/assets/d1b2cd42-8955-4cc9-8ec4-c50317075c25)

## [Linux] OSError: [Errno 30] Read-only file system
- **Symptoms**: when starting System Monitor program at boot using systemd service file from https://github.com/mathoudebine/turing-smart-screen-python/blob/main/tools/turing-smart-screen-python.service the program does not start and the following error appears in the `log.log` file:
```
Started Turing Smart Screen.
 python3[10610]: Traceback (most recent call last):
 python3[10610]:   File "/home/user/Downloads/turing-smart-screen-python/main.py", line 63, in <module>
 python3[10610]:     from library.log import logger
 python3[10610]:   File "/home/user/Downloads/turing-smart-screen-python/library/log.py", line 30, in <module>
 python3[10610]:     RotatingFileHandler("log.log", maxBytes=1000000, backupCount=0),  # Log in textfile max 1MB
 python3[10610]:   File "/usr/lib/python3.10/logging/handlers.py", line 155, in __init__
 python3[10610]:     BaseRotatingHandler.__init__(self, filename, mode, encoding=encoding,
 python3[10610]:   File "/usr/lib/python3.10/logging/handlers.py", line 58, in __init__
 python3[10610]:     logging.FileHandler.__init__(self, filename, mode=mode, 
 python3[10610]:   File "/usr/lib/python3.10/logging/__init__.py", line 1169, in __init__
 python3[10610]:     StreamHandler.__init__(self, self._open())
 python3[10610]:   File "/usr/lib/python3.10/logging/__init__.py", line 1201, in _open
 python3[10610]:     return open_func(self.baseFilename, self.mode,
 python3[10610]: OSError: [Errno 30] Read-only file system: '/home/user/Downloads/turing-smart-screen-python/log.log'
 systemd[1]: turing-smart-screen-python.service: Main process exited, code=exited, status=1/FAILURE
 systemd[1]: turing-smart-screen-python.service: Failed with result 'exit-code'.
 systemd[1]: turing-smart-screen-python.service: Scheduled restart job, restart counter is at 1.
 systemd[1]: Stopped Turing Smart Screen.
```
- **Cause**: the service file provided comes with additional securities `ProtectSystem=full` and `ProtectHome=read-only` that forbid System Monitor program to access sensitive system/user data. If you are running the program for your home directory or a restricted system directory, it will not be able to run properly.
- **Fix**: move the program directory to `/opt/`, or disable security options from the systemd service file

## [Windows] Riot Vanguard blocks the program `inpoutx64.sys`
![219655589-9d4c37e5-102b-4661-a230-6e5120a3f9d7](https://github.com/mathoudebine/turing-smart-screen-python/assets/38615348/9b119825-e397-483d-9518-7b42c4c68353)
- **Symptoms**: when starting System Monitor, a Riot Vanguard pop-up shows up warning about the file `inpoutx64.sys` blocked from loading
- **Cause**: The file `inpoutx64.sys` is not related to System Monitor. It is an old driver that is vulnerable and can be used insecurely, that's why it is blacklisted by Vanguard. It is installed on your computer by some software like Asus OCT, Gigabyte, OpenRGB, Logitech GHub... it is used for fan speeds or RGB leds on some hardware. Once it has been installed on your system, LibreHardwareMonitor library will try to use it to access some hardware sensors, and it will get blocked by Vanguard.
- **Fix**: It is NOT recommended to delete the file `inpoutx64.sys` because it may still be used by some other software, it could create blue screens. You can try to delete these 2 registry keys (please make a backup first):
> * Computer\HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\inpoutx64
> * Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\inpoutx64
If it still does not work after a reboot, then you need to select "Python libraries" as "Hardware monitoring" instead of "LibreHardwareMonitor", but it has less hardware sensors.

## [Windows] Installer / portable zip are flagged by my anti-virus

Some users reported that the Windows packages published for releases are flagged by their anti-virus solution like Avast or NOD32.

![image](https://github.com/user-attachments/assets/cf806a04-3886-4baa-aae1-99fa4979fd39)

### Why are these packages detected as malicious?
Anti-virus software now use [heuristic filters](https://en.wikipedia.org/wiki/Heuristic_analysis) to try to detect new threats that have not yet been identified.
Windows packages can trigger the anti-virus heuristic filters for the following reasons:
- **Python code packaged as an executable:** could disguise some malicious code as a legitimate program
- **DLL loading as administrator:** could load external malicious code, or infect critical system components

Of course it is not possible to know precisely why these packages are flagged by anti-virus software. The heuristic filters are kept secret to prevent them from being bypassed by harmful programs.

### Can I trust this program?
This project is open-source, you can review the code from the main page using Github browser: https://github.com/mathoudebine/turing-smart-screen-python
No security concerns have been reported so far despite the daily activity.

The Windows packages for releases are generated using Github Actions platform on cloud containers from Github. No manual intervention is made, and the files never leave the secured container environment.

The Github actions to generate the packages are available here: https://github.com/mathoudebine/turing-smart-screen-python/blob/main/.github/workflows/generate-windows-packages.yml and https://github.com/mathoudebine/turing-smart-screen-python/blob/main/.github/workflows/generate-windows-packages-debug.yml

Based on this, it is up to you to decide if you trust this project, and add an exception for the installer in your anti-virus settings.

### I still don't want to take any risks
If you still don't trust Windows packages for releases, just download the source code instead:

![image](https://github.com/user-attachments/assets/fd27fcd3-1bcd-4b6b-8cd4-51c97477cd3c)

Then follow [the manual installation procedure](https://github.com/mathoudebine/turing-smart-screen-python/wiki/System-monitor-%3A-how-to-start#linux-macos-windows-developer-mode-manual-installation). You will need to install Python manually and run some commands from a terminal.

## [All platforms] Error 401 fetching OpenWeatherMap API

- **Symptoms**: in logs the following error is displayed: `Error 401 fetching OpenWeatherMap API:` and on the display the weather forecast is replaced by "Please note that using One Call 3.0..."
<img width="50%" height="50%" src="https://github.com/user-attachments/assets/c355f9f8-94f9-4062-ae05-83423ffb4608" />

- **Cause**: the API key you provided for OpenWeatherMap weather forecasts is not subscribed to the "One Call 3.0 API". API keys for the old 2.5 API are not supported by this program because [OpenWeatherMap has deprecated the old 2.5 API](https://openweathermap.org/api/one-call-api)
- **Fix**: subscribe to the OpenWeatherMap One Call 3.0 API. You will need to enter a payment method. As explained in the Configuration window:
  > To display weather forecast on themes that support it, you need an OpenWeatherMap "One Call API 3.0" key.
  > You will get 1,000 API calls per day for free. This program is configured to stay under this threshold (~300 calls/day).
