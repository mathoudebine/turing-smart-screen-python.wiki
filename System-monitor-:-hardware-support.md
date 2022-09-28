Hardware support for system monitor depends on the HW manufacturer and the OS.  
Check this table to know if your hardware is supported by system monitor on your OS: 

✅ Supported / ❕ Supported with limitations (see notes) / ❌ Unsupported / ❔ Untested

|         | Windows                                        | Linux                                        | macOS                                       | Raspberry Pi |
|---------|------------------------------------------------|----------------------------------------------|---------------------------------------------|--------------|
| CPU     | ✅ Intel <br/> ✅ AMD <br/> ❌ No CPU temperature | ✅ Intel <br/> ✅ AMD  <br/> ✅ CPU temperature | ✅ Intel <br/> ✅ AMD <br/> ❔ CPU temperature | ❔            |
| GPU     | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs     | ❕ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs   | ❕ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs  | ❌            |
| RAM     | ✅                                              | ✅                                            | ✅                                           | ❔            |
| Disk    | ❕ Only system disk                             | ❕ Only system disk                           | ❕ Only system disk                          | ❔            |
| Network | ❌                                              | ❌                                            | ❌                                           | ❌            |


Notes:
- CPU temperature not available on Windows platform (untested on macOS).
- **AMD GPU / Windows:**  
    - Some newer models (probably 2019+) are not supported by the pyadl library currently used for reading GPU stats.  
    - Memory usage value (Mb) not available, memory usage (%) available.
- **Nvidia GPU / Linux & macOS**: GPU usage (%) is not supported, only temperature and memory stats

Feel free to add additional info to this table as a PR if you test on other OS / hardware.
