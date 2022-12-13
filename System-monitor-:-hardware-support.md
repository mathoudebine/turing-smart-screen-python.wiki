Hardware support for system monitor depends on the HW manufacturer and the OS.  
Check this table to know if your hardware is supported by system monitor on your OS: 

✅ Supported / ❕ Supported with limitations (see notes below) / ❌ Unsupported / ❔ Untested

|         | Windows (LibreHardwareMonitor integration)               | Windows (Python libraries)                     | Linux                                      | macOS                                       | Raspberry Pi |
|---------|----------------------------------------------------------|------------------------------------------------|--------------------------------------------|---------------------------------------------|--------------|
| CPU     | ✅ Intel <br/> ✅ AMD <br/>                                | ✅ Intel <br/> ✅ AMD <br/> ❌ No CPU temperature | ✅ Intel <br/> ✅ AMD  <br/>                 | ✅ Intel <br/> ✅ AMD <br/> ❔ CPU temperature | ✅ ARM        |
| GPU     | ✅ Nvidia <br/> ✅ AMD <br/> ✅ Intel <br/> ❌ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs     | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs  | ❌            |
| RAM     | ✅                                                        | ✅                                              | ✅                                          | ✅                                           | ❔            |
| Disk    | ✅ Only system disk                                       | ✅ Only system disk                             | ✅ Only system disk                         | ❕ Only system disk                          | ❔            |
| Network | ✅                                                        | ✅                                              | ✅                                          | ✅                                           | ✅            |


Notes:
- **AMD GPU / Windows:**  
    - GPU memory usage not available (this is a hardware limitation: AMD GPUs do not offer a public API for this).
    - Use LibreHardwareMonitor integration if you have a 2019+ GPU, it is not supported by pyadl Python library.  
- **Nvidia GPU / all platforms:** GPU usage may be unsupported if this is not your main GPU (e.g. on a laptop with an integrated Intel GPU)

Feel free to add additional info to this table as a PR if you test on other OS / hardware.
