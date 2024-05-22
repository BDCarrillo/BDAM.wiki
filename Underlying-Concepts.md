BDAM is meant to be a background monitor to keep an eye on assemblers and provide a gui for quotas.  If user-added items are in the queue (or any item, for that matter) it will only remove them if they cannot be built due to a lack of materials.

Checks for buildable or grindable items happen based on the current mode, IE if it's disassembly mode, BDAM will look first for other items to grind.  It will switch modes only if there's nothing for the current mode to do.  Worded differently, if the assembler is in "build" mode, the priority check will be "Build to" items priority 1-3, then "Grind to" items priority 1-3.

BDAM does not move any items via mod magic, and relies on normal conveyor connectivity for inputs/outputs.