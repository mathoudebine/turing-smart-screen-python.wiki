Computer hardware support for system monitor depends on the HW manufacturer and the OS.  

On Windows platforms, you have 2 ways of getting hardware sensors:
* LibreHardwareMonitor which offers optimal HW support, but requires administrator rights
* Python libraries, with some HW limitations (see below)

On other platforms (Linux, macOS) all HW sensors data will be fetched from Python libraries.

Check this table to know if your hardware is supported by system monitor on your OS: 

✅ Supported / ❕ Supported with limitations (see notes below) / ❌ Unsupported / ❔ Untested

|         | Windows (LibreHardwareMonitor integration)               | Windows (Python libraries)                                          | Linux                                                                 | macOS                                                                  | Raspberry Pi ❕ |
|---------|----------------------------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------------|------------------------------------------------------------------------|----------------|
| CPU     | ✅ Intel <br/> ✅ AMD <br/>                                | ✅ Intel <br/> ✅ AMD <br/> ❌ No CPU temperature                      | ✅ Intel <br/> ✅ AMD  <br/>                                            | ✅ Intel <br/> ✅ AMD <br/> ❔ CPU temperature                            | ✅ ARM          |
| GPU     | ✅ Nvidia <br/> ❕ AMD <br/> ✅ Intel <br/> ❕ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD (❌ not with Python 3.12+)<br/> ❕ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD (see note for Python 3.12+)<br/> ❕ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD  (see note for Python 3.12+)<br/> ❕ Multiple GPUs | ❌              |
| GPU FPS | ❌ Nvidia <br/> ✅ AMD (only during GPU 3D usage)<br/> ❌ Intel <br/>                 | ❌                                                                   | ❌                                                                     | ❌                                                                      | ❌              |
| RAM     | ✅                                                        | ✅                                                                   | ✅                                                                     | ✅                                                                      | ❔              |
| Disk    | ✅ Only system disk                                       | ✅ Only system disk                                                  | ✅ Only system disk                                                    | ✅ Only system disk                                                     | ❔              |
| Network | ✅                                                        | ✅                                                                   | ✅                                                                     | ✅                                                                      | ✅              |

Notes:
- **Raspberry Pi 0 / 1 / 2 / 3:**
    - If the display refresh is too slow, follow [this procedure.](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting#raspberry-pi-zero--1--2--3-display-refresh-is-too-slow)
- **Multiple GPUs / all platforms:**  
    - You will not be able to display stats from several GPUs: the System Monitor will auto-select the best GPU to use for "GPU" stats
- **AMD GPU / Linux & MacOS:**  
    - To get AMD GPU support on Linux or MacOS with Python 3.12+, [follow these instructions.](https://github.com/mathoudebine/turing-smart-screen-python/wiki/Troubleshooting#linux--macos-no-supported-gpu-found-with-an-amd-gpu-and-python--311)
- **AMD GPU / Windows:**  
    - AMD GPUs not yet supported with Python libraries and Python 3.12+: use LibreHardwareMonitor or downgrade your Python version
    - GPU memory usage not available (this is a hardware limitation: AMD GPUs do not offer a public API for this).
    - Use LibreHardwareMonitor integration if you have a 2019+ GPU, it is not supported by pyadl Python library.  
- **Nvidia GPU / all platforms:** GPU usage may be unsupported if this is not your main GPU (e.g. on a laptop with an integrated Intel GPU)

Feel free to add additional info to this table as a PR if you test on other OS / hardware.
