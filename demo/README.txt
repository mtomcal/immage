Sample Gallery • Immage desktop

30 copies of the bundled CC0 mountain photograph. Only Summit 05.jpg has a malformed EXIF capture offset. It contains the same trailing invalid byte that triggered the library failure.

01-before.mp4 shows the upstream engine reading 30 photos, falling back to four, and exhausting its restarts.
02-after.mp4 joins three real app-window recordings. The gallery retains all 30 photos and names the one with incomplete information. The editor opens that photo first at 0 EV and then with a saved −1 EV exposure edit. The engine applied the edit between takes.

Upstream engine 6df73332574e732930f56931e354f464d2c54729
Fixed build 1bcfcb954918b3ba73c54590e235e502d7867073 (same code as recorded build 50d6fa68)
