Welcome to the tec-MONITOR wiki!

## JMON BUG

"bug; Ben Grimmett
This has already been covered/resolved, JMON keyboard routines expect the unused data bits to be a predefined value (1), usually set by the pullups of older EPROMs (and on my emu, the 8 pull ups on the underside of the pcb). You can step through the code in a debugger to confirm this and if you don't have the upper bits high it'll lock up the ROM. This can be fixed by a ROM patch or adding pull ups, Ben Grimmett
Mark Jelic The first eprom emulator boards didn't have the pull ups and JMON would lock up. The next iteration had the pull ups fitted and JMON works. This was found when stepping through the code and the key compare routines were checking for 0b111xxxxx which assumed the other bits were high. It's not that its locking up, its just that it thinks you didn't press a button.
As for the fix, when I reported the issue on v1 emulator, it was the general consensus to fix my emulator rather than fix the code as the code was written on the assumptions of a real EPROM was fitted and therefore the code wasn't necessarily buggy...
If you wanted to fix the code, you could just change the key lookup routines to 0b000xxxxx but even then, that is making assumptions which is poor coding. The better fix would be to just logically OR the KB input with 0b11100000 which will keep the code happy on whatever flavor of EPROM you use (Emulated, NMOS, CMOS etc)
Edit: had the bit values ass about - these are correct now. Ben Grimmett
Mark Jelic NMOS and TTL eproms have internal pullups, also it could be a different type of latch or port decoder you've used not having pullups. It could be any device on the data bus that is pulling a line low or not pulling it high that will cause what you're seeing. CMOS eproms and your NVRAM both do not pull the bus either way, they tri-state which is effectively a few megohms when not driven so I don't think you'll see much difference in your NVRAM but would be interesting to know either way.
There are so many variables which could crash JMON because of this bug"
Ben Grimmett
If you were curious, you could write some code to display the kb value on the 7seg display then start swapping out logic until you see it change to isolate the problem.


