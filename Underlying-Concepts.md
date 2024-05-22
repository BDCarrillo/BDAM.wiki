### Overall
BDAM is meant to be a background monitor to keep an eye on assemblers and provide a gui for quotas.  If user-added items are in the queue (or any item, for that matter) it will only remove them if they cannot be built due to a lack of materials.

Checks for buildable or grindable items happen based on the current mode, IE if it's disassembly mode, BDAM will look first for other items to grind.  It will switch modes only if there's nothing for the current mode to do.  Worded differently, if the assembler is in "build" mode, the priority check will be "Build to" items priority 1-3, then "Grind to" items priority 1-3.

BDAM does not move any items via mod magic, and relies on normal conveyor connectivity for inputs/outputs.

### Networking/MP vs SP
The server runs all of the actual interaction with the assembler, while clients supply build list changes/updates.  When closing the assembler menu on a client in MP, a packet will be sent to the server with any changes to the quota.  This is written to the mod storage component of the assembler, and bounced out to other clients in replication range.

In single player, all changes are instant and live.