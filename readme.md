### This EFI is made specifically for my own N050 with all the mods I made

---
This PC specs:
- i7 4500U
- 8GB of RAM
- 1TB HDD  

important for hackintosh:
- Intel Wireless-N 7260
- Random ALPS Trackpad
- [DISABLED] Radeon HD 8600M Series
- HP branded, so Insyde BIOS and several limitations

---

Changes to Config.plist:
- Changed alcid to 3
- OpenCanopy and Bootsound working
- All the HP specific patches listed in [Dortania's Open Core Install Guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/haswell.html#starting-point) are applied here
- OpenCanopy's theme is setted to the MacOS 27 one
- wegnoegpu on boot-args, because my Radeon is not working properly

---

Changes in general:
- Removed VoodooPS2Mouse.kext PlugIn from VoodooPS2Controller, because it was causing conflict and making the trackpad not work. This is actually unecessary because we're not using a PS2 **mouse** on this PC
- Added all the kexts to get wi-fi and Bluetooth working on the 7260, **but** this is not the stock card of this pc, so be careful if you'll be using this EFI, because i bought this card off the internet. The stock one is a Ralink RT3290, that is not compatible with MacOS at all (and also is a pretty terrible card)
- all the AppleID stuff is fixed here, althought this is fixed just for my specific card in the Mini-PCIe slot that **my** mobo uses. 
- There's one SSDT I crafted using SSDTTime, used to fix trackpads on laptops, you might aswell check if this fix is compatible with your computer, because the ACPI tables *might be* different. But if you wanna check, my ACPI table is included in this repo.
---
### AHEM
I am **NOT** responsible for bricked or non-working laptops, unbootable OS because you used my ACPI table in your laptop, accidental thermonuclear bomb creation, intergalactical wars between Apple and hackintoshers and etc.