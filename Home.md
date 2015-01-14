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
'''Note:''' This will take some time and depends on the write speed of your usb disk.  
For the next step we will need a second usb stick or like I used a class 10 16 Gb ssd card where you want to install fedora on.  
Reboot your chromebook with the created usb-stick in it. Press "Ctr-l" at the scary boot screen and then "esc" when seabios is shown. Now choose your usb stick from the list. It will be the first one when you don't have any other usb stick or sd-cards inserted.  
When the boot menu of fedora is shown, press "tab" because we need to add an extra boot parameter. Add `mem=1800mb` to the boot command line. Now boot to fedora live, it is best to have a usb mouse connected at this point, because the touchpad won't work yet.  
Double click the install to hd on the desktop.  
Put is your extra usb stick or like I did an sd-card. Follow instructions on the screen to install when you need to select the hd then select the usb or sd-card where you want to install. Be sure to select the right one. For partitions I used LVM, but custom. I didn't want the swap partition on my sd-card, I will later add a step to create a swapfile on the internal ssd to use.  
When you do it my way then create a partition "/boot" and a partition "/", remove any other partitions on the drive when they are there before doing this.  
Now again just follow instructions on the screen.  
When done just reboot again, press "Ctr-l" on the scary screen followed by "Esc" choose your usb stick or sd-card where you just installed fedora on. When you now are on the boot screen, you won't need to add the extra boot parameter `mem=1800mb`. This was just for booting the live cd.  
When Fedora 20 is booted open a terminal window and type `su` and your root password. You can also use sudo, but you need to have defined your user as administrator at setup or add your user now to group "wheels".  
Once we are root:
```
# yum update
# yum install fedup fedora-release
# fedup --network 21 --product=workstation
```
This will take some time, once done reboot your machine following the above mentioned procedure. You should now see “System Upgrade” in the boot menu from fedora, select that and let it do its thing. Again be patient it will take some time.  
When this is done you will have a working fedora 21 where you can boot into. It just needs some little tweaks to make it better.

Touchpad should work now, but is a bit insensitive to solve that we will create a xorg config file.

Reference: 
 * https://wiki.archlinux.org/index.php/HP_Chromebook_14#Touchpad_Configuration
 * https://fedoraproject.org/wiki/How_to_enable_touchpad_click

```
$ su
# vi /etc/X11/xorg.conf.d/50-cros-touchpad.conf
```

Copy and paste the code below in the file.
 
```
Section "InputClass" 
    Identifier      "touchpad peppy cyapa" 
    MatchIsTouchpad "on" 
    MatchDevicePath "/dev/input/event*" 
    MatchProduct    "cyapa" 
    Option          "FingerLow" "10" 
    Option          "FingerHigh" "10" 
EndSection
```

Now to enable tab to click you can copy paste this below in the file /etc/X11/xorg.conf.d/50-cros-touchpad.conf.
```
Section  "InputClass"
Identifier  "touchpad catchall"
Driver  "synaptics"
MatchIsTouchpad  "on"

####################################
## The lines that you need to add ##
# Enable left mouse button by tapping
Option  "TapButton1"  "1"
# Enable vertical scrolling
Option  "VertEdgeScroll"  "1"
# Enable right mouse button by tapping lower right corner
Option "RBCornerButton" "3"
####################################

MatchDevicePath  "/dev/input/event*"
EndSection
```

Still not done ...

