Welcome to the tec-MONITOR wiki!

## JMON BUG by Ben Grimmett

The JMON keyboard routines have a bug that can cause it to crash due to an assumption about the unused data bits being set to a specific value (1) which is usually done by pull-up resistors on older EPROMs. However, the first version of the EPROM emulator boards did not have these pull-ups and JMON would lock up. This issue was resolved in the next version of the emulator boards by adding the pull-ups. It was found that the key compare routines in the code were checking for a specific value of the data bits (0b111xxxxx) which assumed that the other bits were high, causing the lock up when the correct value was not present.
It's worth noting that other types of EPROMs such as NMOS and TTL EPROMs have internal pull-ups, and it could also be a different type of latch or port decoder that is not pulling the lines high, that is causing the problem. CMOS EPROMs and NVRAM do not pull the bus either way and instead tri-state, which is effectively a few megaohms when not driven. This means that the problem may not be as pronounced with NVRAM.
To troubleshoot this issue, you could write some code to display the kb value on the 7seg display and then swap out different logic components until you see it change, in order to isolate the problem. There are so many variables that could cause JMON to crash because of this bug, so this method could help to pinpoint the specific issue. 


## System calls in CMON
provide a way for a program to request services or functions from the operating system, without needing to know the specific memory locations of those services or functions. This allows for a more modular and flexible design, where the program only needs to know the interface for the service it wants to use, rather than the specific implementation details.
By using system calls, the program can access system-level functionality such as input/output operations, memory management, and inter-process communication, which would otherwise be inaccessible to user-level programs.
Additionally, the use of system calls allows for better security, as it can be used to restrict the access of user-level programs to certain system-level functionality, preventing malicious or poorly written programs from causing harm to the system.
In this specific code, the program uses the C register to specify which system call it wants to make, and then uses a jump table to look up the address of the system call and jump to that address. This allows the program to call the system call without needing to know the specific memory location of the system call, and makes it easy to change or update the system call without affecting the program that uses it.
