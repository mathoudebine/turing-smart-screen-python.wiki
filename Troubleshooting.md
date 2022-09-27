## Cannot open serial port: permission error (Linux)
- **Symptoms**: When running the program the following error appears:  
`[Errno 13] Permission denied: '/dev/ttyACM0'`  
- **Cause**: your user does not have permanent access to TTY devices created by your system  
- **Fix**: adding your user to the group `dialout`, on Ubuntu the command is `sudo usermod -a -G dialout $USER`, should be similar on other distributions  