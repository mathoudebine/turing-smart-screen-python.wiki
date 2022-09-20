Hardware support for system monitor depends on the HW manufacturer and the OS.  
Check this table to know if your hardware is supported by system monitor on your OS: 

| ✅ Supported | ❕ Supported with limitations | ❌ Unsupported | ❔ Untested |
|-------------|------------------------------|---------------|------------|

|         | Windows                                    | Linux                                      | macOS                                      | Raspberry Pi |
|---------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------|
| CPU     | ✅ Intel <br/> ✅ AMD                        | ✅ Intel <br/> ✅ AMD                        | ✅ Intel <br/> ✅ AMD                        | ❔            |
| GPU     | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs | ✅ Nvidia <br/> ❕ AMD <br/> ❌ Multiple GPUs | ❌            |
| RAM     | ✅                                          | ✅                                          | ✅                                          | ❔            |
| Disk    | ❕ Only system disk                         | ❕ Only system disk                         | ❕ Only system disk                         | ❔            |
| Network | ❌                                          | ❌                                          | ❌                                          | ❌            |


Feel free to add additional info to this table as a PR if you test on other OS / hardware.
