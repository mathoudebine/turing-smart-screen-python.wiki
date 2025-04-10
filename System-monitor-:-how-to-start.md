Operating systems supported : macOS, Windows, Linux (incl. Raspberry Pi) and all OS that support Python3  

## Windows: automatic installation (recommended)
Click on this link: [Latest System Monitor release](https://github.com/mathoudebine/turing-smart-screen-python/releases/latest)

At the bottom of the page, under **Assets** download the .exe installer:

![image](https://github.com/user-attachments/assets/253ff114-f58e-4985-a0e5-5cf21f1320c5)

[Installer flagged by your anti-virus? Click here.](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting#windows-installer--portable-zip-are-flagged-by-my-anti-virus)

Run the installer and follow the steps. After installation is successful, you will find the System Monitor program on your Start Menu:

<img src="https://github.com/user-attachments/assets/d3e4940e-ccf1-4941-b470-752d06df8fee" width="60%" height="60%" />

Plug your smart screen to your computer (install the drivers on Windows if necessary) then start the program.
It is recommended to start it as Administrator for best results: right-click > Start as administrator

[Click here to learn how to configure the System Monitor](#configure-system-monitor)

Note: to update to a newer version, follow the same procedure. You will be asked if you want to reinstall `Default themes` and `Default configuration`. If you made changes to the themes installed by default rather than creating a new theme, don't select the `Default themes` option or your changes will be lost.

## Linux, macOS, Windows (developer mode): manual installation

Note: If you have a **Raspberry Pi 0/1/2/3** you may need to [follow this procedure to avoid your screen being too slow.](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting#raspberry-pi-zero--1--2--3-display-refresh-is-too-slow)

If you encounter any issue following this procedure, check the [**Troubleshooting page**](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting). Most common issues are listed here.

### 1. Install Python 3.x and Git 
Download and install Python 3.x for your OS: https://www.python.org/downloads/  
For Linux OS, you also need to install the Python Tk library: [see here](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting#all-os-tkinter-dependency-not-installed)

Git is a software used to download open-source projects from public repositories. It will be used here to download some Python dependencies like [this fork of GPUtil](https://github.com/mathoudebine/gputil) that I'm maintaining because its author has stopped supporting it.

- Linux platforms: install `git` package from your Package Manager (apt, pacman...)
- Windows platforms: download Git software [from here](https://git-scm.com/download/win) and install it with default options.
- MacOS platforms: [follow instructions here](https://git-scm.com/download/mac)

### 2. Download this project
You can download a specific release from the [Releases sections](https://github.com/mathoudebine/turing-smart-screen-python/releases)  
Click on a release then download "Source code" archive below.  
If you want a more up-to-date version, you can clone the repository with Git.  

### 3. Install Python dependencies
NOTE: it is recommended to create and use a Python virtual environment for this project because it needs specific versions of its dependencies.
Install required Python modules for this project:  
`python3 -m pip install -r requirements.txt` / `python.exe -m pip install -r requirements.txt`  

### 4. Start the configuration wizard
Plug your smart screen to your computer (install the drivers on Windows if necessary)  

Start the configuration wizard: run `python3 configure.py`, `python.exe .\configure.py`, `py -3 configure.py` ... depending on your OS  

**Note:** on Windows, run the wizard **as administrator** for best results (i.e. in a terminal run as admin.). If you don't have admin rights on your machine, just run it and follow instructions in red from the GUI.
 
## Configure System Monitor

[Identify your smart screen model](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Hardware-revisions)  

Select your theme, display model, network interfaces... then click `Save settings`  

<img src="https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/docs/config_wizard.png" height="400" /> 
 
You can also edit the `config.yaml` manually in the main program directory.  

## Start the System Monitor
* From the configuration wizard, once you have configured the program, click on `Save and run`
* In a terminal, run `python3 main.py`, `python3.exe .\main.py`, `py -3 main.py` ... depending on your OS  

**Note:** if you are on Windows and selected "Automatic" or "LibreHardwareMonitor" as Hardware Monitoring during configuration, then you need to start the program **as administrator** (i.e. in a terminal run as admin.). If you don't have admin rights on your computer, run the configuration wizard again and follow the instructions in red.

You should now see animated content on your smart screen!  
If program is not working, check the `log.log` file content, and the [Troubleshooting page](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting).
If you find some issues, please [search or report it here](https://github.com/mathoudebine/turing-smart-screen-python/issues)  
While the program is running, a tray icon ![Icon](https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/icons/monitor-icon-17865/24.png) is created in your tray / status bar / notification area depending on your OS.

## Stop the program
To stop the program:
* use the tray icon ![Icon](https://raw.githubusercontent.com/mathoudebine/turing-smart-screen-python/main/res/icons/monitor-icon-17865/24.png) right-click on it and select "Exit" or "Configure" to open the Configuration window again.
* from the terminal: enter Ctrl+C to stop the program

Both ways will stop the program cleanly, by sending current frame to the screen before exit.

## Run system monitor at startup
After you successfully configured and started the System Monitor, you can run it at startup.
This step depends on your OS. You can find online documentation by searching "[your OS] run program at startup".
Here is the procedure for popular OS:

### a. Windows
Because the system monitor needs to be run as administrator on Windows, the only way to start it at boot is by creating a Scheduled Task.
* From your search bar, search and open "Task Scheduler"
* From the scheduler, select "Create Basic Task" from the right panel.
* From the trigger page, select **"When I log on"**.
* From the action page, select "Start a program".

| Program installed using Windows Installer | Program installed from Python sources |
|-------------------------------------------|---------------------------------------|
| • In the "program/script" field, browse and select the `main`/`main.exe` program from `C:\Users\[your user name]\AppData\Local\Programs\Turing System Monitor`. If you don't see AppData folder you may need to [show hidden files in Explorer](https://www.howtogeek.com/446/show-hidden-files-and-folders-in-windows/)<br>• In the "Start in" field, enter the complete path to the folder of this project e.g. `C:\Users\[your user name]\AppData\Local\Programs\Turing System Monitor` | • In the "program/script" field, browse and select the `pythonw.exe` program (note the 'w' in the name). To know where this program is located on your computer, run `where pythonw.exe` from a command-line.<br>• In the "Add arguments" field, just type `main.py`<br>• In the "Start in" field, enter the complete path to the folder of this project e.g. `C:\Users\You\Documents\turing-smart-screen-python\` |

* In the "Finish" tab, select "Open the properties dialog for this task..."
* In the Task Properties dialog on the General tab, select "Run with highest privileges"
* Change user to "Administrator" or the equivalent in your language

You now have created the scheduled task that will start your project at logon.  
Be sure to have configured the system monitor correctly in `config.yaml`.  

To test the task, on the left panel of the Task Scheduler select "Task Scheduler Library" then find your task in the list. Right-click on it and select "Run".  
Use the Task Scheduler interface to start/stop the program from the task (right-click then "Run" / "End").  
The system monitor will run in background and display a tray icon when running.  
If you have any trouble or the program does not start at boot, check the `log.log` file in the program folder and the [Troubleshooting page](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting).

Check also: [how to run when the display is plugged](https://github.com/mathoudebine/turing-smart-screen-python/discussions/734)

### b. Linux OS with systemd (Ubuntu, Debian...)
A systemd configuration file is provided for this project in the `tools/` sub-folder.  
  
First, copy/move the `turing-smart-screen` folder to `/opt/` (or to use another folder, update `tools/turing-smart-screen-python.service` with your new `WorkingDirectory=`)  

**Note: if the `turing-smart-screen` folder is in your home directory, you need to edit `tools/turing-smart-screen-python.service` and remove the line `ProtectHome=read-only` otherwise you will have errors like `OSError: [Errno 30] Read-only file system`**  

Edit the systemd service file in `tools/turing-smart-screen-python.service` and replace `User=YOUR_USERNAME_HERE`

Install the systemd service by copying the configuration file using the command below.  

```bash
# Note: you may need to run this command as root / with sudo
cp tools/turing-smart-screen-python.service /etc/systemd/system/
```

Enable, then start the new `turing-smart-screen-python.service`:
```bash
# Note: you may need to run these commands as root / with sudo
systemctl daemon-reload
systemctl enable turing-smart-screen-python.service
systemctl start turing-smart-screen-python.service
```

This service will now automatically run the python script on boot.
If you have any trouble or the program does not start at boot, check the `log.log` file in the program folder and the [Troubleshooting page](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting).