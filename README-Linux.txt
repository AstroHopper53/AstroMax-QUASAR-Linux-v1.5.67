AstroMax Quasar 1.5.67 for Linux - installation
===============================================

WHAT YOU NEED
  - A 64-bit Intel or AMD computer (mini PC, laptop or desktop). This package does NOT run on a Raspberry Pi.
  - Ubuntu / Xubuntu 24.04 (recommended). Other Debian-based systems from Ubuntu 22.04 or Debian 12 should work too.
  - An internet connection during the installation.

Nothing else has to be installed first:
  - Plate solving is built in, with its own star catalogue. You do NOT need ASTAP.
  - Guiding is built in (AstroMax Guide). PHD2 is optional.
  - The INDI drivers for mounts, focusers, filter wheels, rotators, flat panels and domes are inside the package.
    (Linux uses INDI, not ASCOM.)
  - ZWO, ToupTek, Player One and Moravian cameras are supported directly.


INSTALL
  1. Download  AstroMax-Quasar-1.5.67-linux-amd64.deb
  2. Open a terminal and run these commands one by one:

       cd ~/Downloads
       sudo apt update
       sudo apt install ./AstroMax-Quasar-1.5.67-linux-amd64.deb

     The "./" in front of the file name is required. While you type your password nothing appears on the screen -
     that is normal. A note that the download is "performed unsandboxed as root" is harmless.
  3. Log out and log in again (or restart the computer) ONCE. This gives your user access to USB and serial devices.
  4. Start "AstroMax Quasar" from the application menu (or type:  astromax-quasar ).


FIRST START
  1. The program starts with a 30-day trial. If you have a licence key, enter it in the licence window.
  2. Connect your equipment to USB and switch it on.
  3. Open DEVICES and press "Find equipment". Choose your mount, main camera, guide camera, filter wheel and focuser.
     Leave the rest as "not used".
  4. Press "Connect everything", then "Save profile". Next time one press connects all of it.
  5. Before the first night, check your location and the focal length of your telescope.


CONTROL FROM A PHONE OR TABLET
  - In AstroMax open DEVICES. The "Phone remote" box shows an address and a six-digit code. Type the address into the
    phone's browser and enter the code, or press "QR code and home screen setup" and scan the QR code.
  - The phone and the computer must be on the same network.
  - To use it like an app, add the page to the phone's Home Screen.
  - If you have a firewall switched on:  sudo ufw allow 8421/tcp


UPDATE
  Close AstroMax, download the newer .deb and install it the same way. Your settings and profiles are kept.


REMOVE
  sudo apt remove astromax
  Your settings stay in the folder  ~/.astromax


IF SOMETHING DOES NOT WORK
  - A camera or mount is not found: did you log out and in after the installation? Then unplug the USB cable and plug
    it in again.
  - The program does not open: run  astromax-quasar  in a terminal and send us what it prints.
  - Please send the log file  ~/.astromax/astromax.log  and describe what you did and what you saw.
    (The folder is hidden - press Ctrl+H in the file manager to see it.)


Web:  https://astromax.net/
Clear skies!
