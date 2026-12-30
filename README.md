# C64 Disk Writer

A small Windows XP front end for [OpenCBM](https://spiro.trikaliotis.net/opencbm). It writes C64 disk images (D64) and program files (PRG) to real 5.25" disks using a Commodore 1541 drive, then reads them back to verify every byte. It can also back up your own disks to D64 images.

It is a single `.hta` file and needs no installation besides OpenCBM.

![C64 Disk Writer main window](screenshot.png)

*Preview with sample data. The window looks slightly different on Windows XP.*

## Requirements

- Windows XP (32-bit) with a built-in parallel port
- XM1541 (tested) or XA1541 cable. An **XE1541 cable does not work** with OpenCBM.
- Commodore 1541 or 1541-II
- OpenCBM, tested with 0.4.99.104
- DD disks (360 KB, 48 tpi). HD disks (1.2 MB) are unsuitable.

## Installing OpenCBM on Windows XP

1. Set the parallel port to SPP/Bidirectional in the BIOS, not ECP.
2. Unpack OpenCBM, for example to `C:\opencbm`.
3. Open `cmd` in the folder containing `install.cmd` and run:

   ```
   install.cmd xa1541
   ```

   Do not double-click `install.cmd`: without a parameter it installs support for the ZoomFloppy USB adapter.

4. If it asks for an administrator password although your account is already an administrator, skip that check:

   ```
   install.cmd --internal_call_elevated xa1541
   ```

5. Switch off the PC and the drive, connect the cable, switch both on and test:

   ```
   cd /d "%ProgramFiles%\opencbm"
   cbmctrl detect
   ```

   A working setup reports `8: 1541-II`.

## Usage

1. Copy `c64-disk-writer.hta` to the XP machine and double-click it.
2. Click **Detect drive**.
3. Choose the games folder and select a game.
4. Click **Write + Verify**.

Do not close the console windows while a job is running. A green status means the disk was written and verified, a red one explains what went wrong.

| File type | What happens |
| --- | --- |
| D64 | Overwrites the entire disk. "Format first" is switched on automatically. |
| PRG | Adds one file to a formatted disk, so several fit on one disk. |

### Writing several disks

1. Select several games with Ctrl or Shift + click.
2. Click **Write + Verify**. The program asks for each disk in turn.

Each D64 needs its own disk. PRG files share disks: with "format first" they are spread over as many disks as needed, without it they all go to the inserted disk. The status bar shows how many of the 664 blocks per disk the selected files need. Before adding files to a used disk, the program checks its free space. If a disk fails, you can try another one or skip it. A summary appears in the log at the end.

### Backing up a disk

1. Choose the folder for the image and insert the disk. For valuable disks, cover the write-protect notch first.
2. Click **Back up disk to D64** and confirm the file name.

If sectors cannot be read, the affected tracks are shown and you decide whether to keep the incomplete image.

### Speed

**Faster (serial2)** speeds up transfers. It only works if the 1541 is the only device on the cable.

## Limitations

- D64 images with 35 or 40 tracks only
- Error info stored in a D64 is not written, so some copy-protected games will not start
- Backups cover the standard 35 tracks. Copy protection is not preserved, so backups of original games often do not run.
- G64 and NIB images are not supported
- PRG names are shortened to 16 characters without special characters. Games that load further files by name may need a D64 version instead.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Formatting fails at a certain track | Usually a bad disk. Try another one, then clean the drive head with isopropyl alcohol. |
| No drive found | Check power, the cable type and the BIOS port mode. |
| XP asks to format your USB stick | The stick is probably exFAT. Use FAT32. |
| Controls stay locked | Close the console window, click **Unlock controls**, then **Reset drive**. |

Two OpenCBM behaviours worth knowing:

- `cbmforng` prints `00, OK` even after giving up on a bad disk. This program checks the track table instead.
- `d64copy` can return success despite errors, and `instcbm --check` does nothing in 0.4.99.104. Only reading back and comparing is reliable.

## Game images

This repository contains no games. Please do not add any: most are protected by copyright.

## License

[MIT](LICENSE). OpenCBM is a separate project under the GPLv2 and is not included here.
