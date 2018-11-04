# Rooting the Doogee S80

Howdy y'all,

The Doogee S80 is rooted in the standard way, and there is no OEM
unlock code required.  We do not yet have a ROM update with which to
finish the rooting process, but that should come soon enough.

For the following instructions, I assume that you have `adb` and
`fastboot` installed, and that everything important is backed up from
your S80.  This will wipe all of memory.

--Travis


## Developer Mode

Developer mode is enabled in the standard way:

1. Go to Settings/System/About Phone.

2. Click on Build Number repeatedly until you are told that developer
   mode is enabled.

3. Go to Settings/System/Developer Options

4. Enable USB Debugging.


## Bootloader Unlock

After you've enabled USB debugging, you can unlock the bootloader.
This will erase all user data in your device, so be sure to back up
everything first.

1. Run `adb reboot bootloader` to reboot into fastboot mode.

2. The bottom left of the screen will say `=> FASTBOOT mode...`.

3. Run `fastboot flashing unlock` to unlock the bootloader.  This will
   erase all user data.

4. Repeat the Developer Mode instructions above, as the erasure will
   disable developer mode.

## Partition Dumps

TODO

## Root Privileges

TODO

