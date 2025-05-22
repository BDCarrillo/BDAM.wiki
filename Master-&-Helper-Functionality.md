### General Info
Helper and Master mode are unavailable for assemblers that are not enabled, have conveyor connections (push/pull) off, or if they are using Keen's cooperative mode.

Only one assembler per grid can be designated as a master.

### Helper Info
Designate assemblers as helpers by turning on BDAM Helper Mode, and leave Cooperative Mode OFF.  They will await orders from the master assembler.

### Master Info
Designate a singular assembler as the Master by turning on BDAM Master Mode.  This assembler should also be placed into BDAM Auto Queue Control and have the desired component/item numbers set.  The master assembler will divvy out work to helpers if the order will take longer than the update cycle (currently 10 seconds).  It will evenly split work amongst all available helpers (that have nothing in queue), and whatever amount isn't evenly divisible will be handled by the master.  Ideally all (master and helper) assemblers should be similarly configured with upgrade modules and storage connectivity.

If you don't see any orders being sent to the helpers, ensure your Master's Max Queue amount is larger than what it can process in a 10 second window.

The master will switch the modes of the helpers automatically as needed.

### Performance Notes
This is far superior to the Keen system where helpers (cooperative mode enabled assemblers) poll all other assemblers and designate an internal master each update cycle.  They then grab from the master with no concept of balancing or even distribution, just an arbitrary tidbit.  The approach BDAM takes is far simpler as cached values are used to check for helpers, and if their queue is empty they are tallied up.  Each helper then gets an even portion, with the master assigned work + the remainder at the end, meaning far fewer updates and checks per update cycle.