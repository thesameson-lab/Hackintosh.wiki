Hey folks,

I’ve been hard stuck at installing my system via opencore for the past few hours and can’t seem to get over the problem I currently have. I followed the normal OpenCore Desktop Guide and prepared the USB Installer as mentioned. Note that im coming from a Clover system beforehand.

The problem is, I’m always stuck at the „3. XNU / Kernel Handoff“ as mentioned in „macOS Boot Process“ during the guide.
More specifically at „[EB|#LOG:EXITBS:START]“. Thanks to the guide i found a few things I could do to overcome this error, sadly none of those worked. So I’m hoping for some sort of other ideas/help that you folks can provide.

My system config is as following:
Crucial MX500 1 TB
i7 8700k 3,7GhZ 1151
Asus RoG Maximus X Hero Intel Z370
Sapphire Radeon RX 580 Pulse


Things i tried so far:


# Booter Issues

## Disabling DevirtualiseMmio 
—> 1. try:  Cant get to selection screen (Just Blackscreen) —> 2. try: Getting to selection Screen, selecting „Install Mac OS“ but stuck at same point as always --> 3. try (After disabling & removing my additional Ethernet Kext and Adding agdpmod=pikera)- nothing changed.

## Disabling SetupVirtualMap 1
-> 1. Try: Getting to Selection Screen, Selecting „Install Mac OS“ but stuck at same point as always

## Enabling RebuildAppleMemoryMap while Disabling EnableWriteUnprotector and Enabling SyncRuntimePermissions 1
->1. Try: Same as above.

## Disabling RebuildAppleMemoryMap while Enabling EnableWriteUnprotector and Disabling SyncRuntimePermissions
-> Shouldnt work, because I can find the Statement „OCABC: Mat Support is 1“ which implies my Firmware has MAT
-> Try 1: Same as above

# Kernel Issues
## Disabled AppleXcpmCfgLock and AppleCpIPmCfgLock (Were enabled before)
->Try 1: Same as above

## Enabled AppleXcpmExtraMsrs T
->Try 1:  Same as above. 

# Misc

## Changed  AAPL,ig-platform-id  from iGPUn(07009B3E ) to discrete GPU (0300923E)
Nothing changed, log:


# UEFI Issues
## Enabled ProvideConsoleGop (Had it on before, nothing changed when turning it off)

