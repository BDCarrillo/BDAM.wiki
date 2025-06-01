### General Info
Helper and Master mode are unavailable for assemblers that are not enabled, have conveyor connections (push/pull) off, or if they are using Keen's cooperative mode.

Only one assembler per grid can be designated as a master.

### Helper Info
Designate assemblers as helpers by turning on BDAM Helper Mode, and leave Cooperative Mode OFF.  They will await orders from the master assembler.

### Master Info
Designate a singular assembler as the Master by turning on BDAM Master Mode.  This assembler should also be placed into BDAM Auto Queue Control and have the desired component/item numbers set.  The master assembler will divvy out work to helpers if the order will take longer than the update cycle.  If there are no helpers found, the master will act a normal assembler and try to do the entire amount based on the Max Queue.  If there are helpers found, then the master will assign itself an amount it can process per update cycle, and will assign each helper what it can process in this same time period.

The master will switch the modes of the helpers automatically as needed.

### Performance Notes
This is far superior to the Keen system where helpers (cooperative mode enabled assemblers) poll all other assemblers and designate an internal master each update cycle.  They then grab from the master with no concept of balancing or even distribution, just an arbitrary tidbit.  The approach BDAM takes is far simpler as cached values are used to check for helpers, and if their queue is empty they are tallied up.  The master and each helper then gets a portion of work that it can complete in the update cycle, meaning far fewer updates and checks overall.