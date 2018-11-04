# Doogee S80 Talkie Firmware

The Doogee S80's walkie talkie function uses firmware from
`/system/etc/talkie` to manage its C5000 baseband chip.  These notes
refer to version `ver0.5.1_470M_TONE`, but other versions are expected
to be similar.

The firmware runs the Freescale MQX embedded operating system, with
the same HRC5000 baseband chip as the Tytera MD380.  It communicates
with the host through a UART serial protocol.


## First Impressions

First grab the firmware with `adb pull /system/etc/talkie/update.bin`
and then move the update to a filename of the version in `adb shell
cat /system/etc/talkie/NOTE`

A hex editor quickly shows that the file begins with an ARM/Thumb
interrupt vector table.  The first 32-bit word (`0x2000fef0`) is the
initial stack pointer, so we know that there must be a block of RAM at
`0x20000000`.  

```
% hd ver0.5.1_470M_TONE.bin | head -n 9 
00000000  f0 fe 00 20 91 51 00 00  41 62 03 00 41 62 03 00  |... .Q..Ab..Ab..|
00000010  41 62 03 00 41 62 03 00  41 62 03 00 00 00 00 00  |Ab..Ab..Ab......|
00000020  00 00 00 00 00 00 00 00  00 00 00 00 0f 61 03 00  |.............a..|
00000030  41 62 03 00 00 00 00 00  85 61 03 00 41 62 03 00  |Ab.......a..Ab..|
00000040  41 62 03 00 41 62 03 00  41 62 03 00 41 62 03 00  |Ab..Ab..Ab..Ab..|
*
00000400  ff ff ff ff ff ff ff ff  ff ff ff ff fe ff ff ff  |................|
00000410  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
```

The second word, which is the entry point at which the chip will begin
execution, is very low in memory at `0x00005191`.  (Odd addresses imply
Thumb mode, so the code will actually start at `0x00005190`.)  The other
interrupt handlers, where they are defined, are all near the end of
the ROM, whose length is just `0x0003F001`.

So we might reasonably assume that the update is installed to address
zero.  If this guess were correct, then at `0x00036240` we ought to
find a sort of null interrupt handler, because so many different
interrupts use that address.  Unfortunately, the code at that location
is part of a much larger function, so our image does not begin at
zero.

Another option is that the image might be loaded just after a
bootloader.  The Tytera MD380 firmware does this, loading 48kB after
the beginning of Flash to allow for a loader application.  As these
are both Chinese radios, perhaps they use the same technique?

Running the math, our first pointer at `0x5190` is within the first
20K of code, so perhaps the image loads to the 16K boundary at
`0x4000`?  Sure enough, that places what looks like an entry function
at `0x5190` and a panic or debugging routine at `0x36240`.  We now
have a loading point!

Among the strings, we find references to `Freescale/Freescale MQX`,
which is the embedded operating system.

## Loading in IDA Pro

TODO

## Loading in Binary Ninja

TODO



