##  [All OS] System monitor does not start: smart screen stay blank

Try to get error logs from the program: 
* if you run the program from a command-line, errors from the Python interpreter will be printed in the same window
* if you run the program automatically at boot (e.g. from the Task Scheduler) you can find logs in the `log.log` file from the project main folder

When you have located your error from the logs, search it on this page or in the [existing issues](https://github.com/mathoudebine/turing-smart-screen-python/issues?q=is%3Aopen+is%3Aissue+label%3Abug)

##  [Linux] Cannot open serial port: permission error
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
- **Fix**: find the path of your `python.exe` / `pythonw.exe` program using the command `where python` and create in the same folder `python.exe.config` and `pythonw.exe.config` text files with both the following content:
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

## [Linux / MacOS] "No supported GPU found" with an AMD GPU and Python 3.11+
- **Symptoms**: System monitor displays "No supported GPU found" with an AMD GPU, and no GPU stats are displayed on the screen
- **Cause**: For Python 3.11+, the `pyamdgpuinfo` library isn't available as pre-built Wheel package for Python3.11+ in Pip repositories.
- **Fix**: Install some packages manually: you need `python3-dev`/`python3-devel` and `libdrm-dev`/`libdrm-devel`, then install `pyamdgpuinfo` manually with Pip:
``` bash
python3 -m pip install pyamdgpuinfo
```

## [All OS] Tkinter dependency not installed