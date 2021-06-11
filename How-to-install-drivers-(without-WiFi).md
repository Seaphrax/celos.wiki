# How to install drivers without any WiFi drivers present
* [With an alternate device/operating system](#alternate)
* [With USB tethering](#tethering)

<div id="alternate">

<hr>

### Install WiFi Drivers with an alternate device/operating system:
The best option for installing all of your system drivers without any WiFi drivers present is to first install WiFi drivers. Since CelOS 1 is based on Ubuntu 20.04 you will be looking for .deb files listed on Ubuntu 20.04

You will first need a second device with Wireless access

You will need to use this website: https://pkgs.org to locate the name for your package, once you have done that ensure that you are using the latest driver version (if there is a link under "Ubuntu Updates Restricted" you should use that.) Once you have clicked that link you should find a link next to "Binary package" and install it. Then move the .deb file to your USB drive.

Once you have plugged the USB drive into the device with the WiFi driver issues you should move the .deb file into your home directory. Once in your home directory you will need to install the contents of the binary file from your terminal with `sudo dpkg -i <filename>.deb`, if it states that there were "errors" then you may need to install dependencies by running `sudo apt --fix-broken install`

After this you should reboot your system, go into your driver manager and select your driver if it is not selected already.

</div>

<hr>

<div class="tethering">

### Install drivers via USB tethering.
On your mobile device (on both Android and iOS) there should be an option for WiFi tethering via a USB. This will act as a make-shift Ethernet connection. Once this connection has been established you should be able to install the required packages for your WiFi Drivers via the terminal using APT. It is recommended that you search online which packages are required for your hardware.

</div>