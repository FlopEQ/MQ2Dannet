# MQ2DanNet Patch Notes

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

