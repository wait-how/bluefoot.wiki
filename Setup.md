1. Download Raspberry Pi OS (64-bit version is a bit faster but not required?), write to SD card
2. Boot and connect to internet via Ethernet or Wi-Fi
  - Instructions for connecting to eduroam are [here](https://forums.raspberrypi.com/viewtopic.php?p=353961#p353961) (need to reboot for the config files to take effect)
  - Enumerate network interfaces: `pi@pi:~ $ iwconfig`
  - Test internet connection: `pi@pi:~ $ ping 8.8.8.8` (should get a response unless Google is down)
3. Run all updates: `pi@pi:~ $ sudo apt-get update && sudo apt-get upgrade` (this may take a while)
4. Pull bluefoot GitHub repository: `pi@pi:~ $ git clone https://github.com/PICOVERAVR/bluefoot`