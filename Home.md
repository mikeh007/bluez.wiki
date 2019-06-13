Welcome to the bluez_experimental wiki!

I'm experimenting with Bluez which - depressingly - seems a fairly flaky stack,  having been only partially tested in original form and 'patched to death' down the years.

Root reason is that I'm experimenting with File Transfer from Android devices into Ubuntu variants,  as a precursor to doing same on OpenWRT with the same stack. 

I find there are bugs in the bluetoothd  daemon around GAP attribute handling,  which are to do with some phones not sending a GAP attribute when discovered,  and so when attempting a transfer, the BlueZ stack reloads the cache of services,  finds no GAP attribute, and promptly aborts the transfer-in. 

Basic problem is the monstrous over-heavy specification of Bluetooth itself:  can you believe the Core Specification document  *alone* (before you dig into profiles and other side documents) runs to well over 2,800 pages across 7 'volumes' ?    Compared to the simple elegance of IP,  bluetooth is a nightmare.  
 
Hoping to find that the various forked versions have been improved / repaired. 

MH 
London
