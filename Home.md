Welcome to the Usb-boot-chromebook wiki!

Some documentation on how to create and install Fedora 21 on HP chromebook 14.
 
I assume you already put your chromebook in dev mode. If not see for [all chromebooks](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices) and for [HP chromebook 14](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices/hp-chromebook-14)  
Now we need to enable usb boot and legacy boot. Open a crosh window by pressing `Ctr-t` in the browser then enter `shell` to get to the shell.
```
Welcome to crosh, the Chrome OS developer shell.

If you got here by mistake, don't panic!  Just close this tab and carry on.

Type 'help' for a list of commands.

crosh> shell
chronos@localhost / $ sudo crossystem dev_boot_usb=1 dev_boot_legacy=1
```
You can now on a reboot press `Ctr-l` at the scary screen to boot legacy images from usb or sd-card. `Ctr-d` will boot into dev-mode chromeos.  
Sadly it is not possible to boot directly a live iso from fedora 21 on a chromebook. See [this bug on redhat.com](https://bugzilla.redhat.com/show_bug.cgi?id=1135793)  
We first are going to install fedora 20 and then upgrade to fedora 21. So of to downloading a fedora 20 live image [in the archive section](http://archive.fedoraproject.org/pub/fedora/linux/releases/20/Live/x86_64/).  
I like the lxde image, because of the low memory footprint. So some of the adjustments can differ from the lxde image on other desktop environments, because that is the one I am using.  
Once you are done downloading we need to put the image on a usb stick. We are using `dd` for that, but there are also other tools available, only not on a chromebook. Just google usb pendrive linux or something to find them.  
We downloaded or image before and going to put it on a usb stick with `dd`.
'''Note:''' You need to determine which device your usb is. you can do this with plugging in your usb stick and then look at the last lines of the output of `dmesg`. In my case below it is `/dev/sdc` Also be sure to unmount the device in the filemanager (click the eject button). 
```
Welcome to crosh, the Chrome OS developer shell.

If you got here by mistake, don't panic!  Just close this tab and carry on.

Type 'help' for a list of commands.

crosh> shell
chronos@localhost / $ cd ~/Downloads
chronos@localhost ~/Downloads $ ls -al *.iso
-rw-r----- 1 chronos chronos 663748608 Jan 12 00:05 Fedora-Live-LXDE-x86_64-20-1.iso
chronos@localhost ~/Downloads $ sudo dd bs=1M if=Fedora-Live-LXDE-x86_64-20-1.iso of=/dev/sdc
```
 
