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
- **Fix**: find the path of your `python.exe` program (usually in `C:\Users\You\AppData\Local\Programs\Python\Python3XX\`) and create a `python.exe.config` text file with the following content:
```
<configuration>  
   <runtime>  
      <loadFromRemoteSources enabled="true"/>  
   </runtime>  
</configuration>  
```
