# Changelog

## 1.2.0 - 2026-12-29

- New: back up real disks to D64 images, with a report of unreadable sectors
- New: write several images in one go. Each D64 gets its own disk, PRG files are packed together.
- A series asks for each disk, warns if a disk it has just written is still inserted, and lets you retry or skip after an error
- New: shows how many of the 664 blocks the selected PRG files need, and checks free space and file names before adding files to a used disk
- Confirmed on real hardware: disk backup, a series of two D64 images, two PRG files on one disk (Windows XP, XA1541, 1541-II)

## 1.1.0 - 2026-12-29

- User interface, comments and documentation translated to English
- Renamed from `C64-Disketten-Schreiber.hta` to `c64-disk-writer.hta`
- Version number shown in the log
- No intended change to how disks are written. Confirmed on real hardware with D64 images (Windows XP, XA1541, 1541-II).

## 1.0.0 - 2026-12-29

- First working version (German user interface)
- Format, write, read back and compare D64 and PRG files
- Fixed: "Number expected" script error on Windows XP when sorting the file list
- Confirmed on real hardware: Windows XP, XA1541 cable, 1541-II
