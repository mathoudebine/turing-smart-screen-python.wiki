## Cannot open serial port: permission error (Linux)
- **Symptoms**: When running the program the following error appears:  
`[Errno 13] Permission denied: '/dev/ttyACM0'`  
- **Cause**: your user does not have permanent access to TTY devices created by your system  
- **Fix**: adding your user to the group `dialout`, on Ubuntu & Debian the command is `sudo usermod -a -G dialout $USER`  
On ArchLinux the group is `uucp`, the command is `sudo usermod -a -G uucp $USER`