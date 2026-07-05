# MQ2DanNet Patch Notes

## FlopEQ Test Build - 2026-07-05

### DanNet Message Routing
* Fixed unsafe incoming WHISPER/SHOUT forwarding from the Zyre actor thread by routing messages through the actor pipe.
* Updated the main receive path to decode forwarded DanNet command messages instead of discarding everything except PING/PONG.
* Corrected the incoming message frame order so group commands such as `/dga`, `/dgexecute`, `/dgtell`, and direct commands such as `/dexecute` continue to unpack sender, group, and payload correctly.
* Rebuilt and deployed the test DLL/PDB to the test MacroQuest plugins folder.

## FlopEQ Test Build - 2026-06-30

### Stability & Safety
* Fixed locked vector removal logic so erased iterators are handled safely.
* Fixed locked queue removal logic so matching entries are actually removed instead of leaving stale queue data behind.
* Fixed uppercase escape handling so encoded characters are converted correctly.
* Added safer `/dobserve` and `/dquery` argument loops so command parsing stops at the intended limit.
* Adjusted `/dquery` whisper timing so the response command is sent before the delay.

### Build & Packaging
* Removed unused legacy subprojects from this source copy.
* Added build wiring for the current local MQ source tree and vcpkg dependency paths.
* Verified Release x64 build and deployed the test DLL to the test MacroQuest plugins folder.
