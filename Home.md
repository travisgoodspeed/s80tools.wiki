Howdy y'all,

Welcome to the s80tools wiki!  The name is a slight misnomer, as we don't yet have any tools for the S80, but by taking thorough notes we hope to write some soon.  If you'd care to help, this wiki is the place to start.  Please send pull requests my way if you discover something new, and with a little luck, we can make this into the phone that every ham radio operator has to carry.

[[Firmware]] from the walkie talkie portion of the phone can be extracted and reverse engineered.  It loads at 0x4000 and is based around a Freescale microcontroller talking to the HRC5000 baseband chip that was used in the MD380.

The [[HcTTalkie_App]] is a regular old Android app that communicates with the talkie controller to allow for analog and digital voice.  If we can understand it well enough to rewrite it, then adding support for communicating with analog ham radio repeaters shouldn't be very difficult.

[[Rooting]] the Doogee S80 requires no OEM unlock codes, and it can be performed with the standard Android `flashtool`.  We are still waiting on a firmware update from Doogee in order to experiment further without risking bricking the phones.

73 from Knoxville,

Travis KK4VCZ