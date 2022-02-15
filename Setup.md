## Basic Setup
1. Download Raspberry Pi OS (64-bit version is a bit faster but not required?), write to SD card
2. Boot and connect to internet via Ethernet or Wi-Fi
  - Instructions for connecting to eduroam are [here](https://forums.raspberrypi.com/viewtopic.php?p=353961#p353961) (need to reboot for the config files to take effect)
  - Enumerate network interfaces: `pi@pi:~ $ iwconfig`
  - Test internet connection: `pi@pi:~ $ ping 8.8.8.8` (should get a response until you Ctl-C)
  - Get IP address: `pi@pi:~ $ ifconfig`, look at the paragraph starting with `eth0` for Ethernet and `wlan0` for Wi-Fi. The address should be the `inet` flag.
  - SSH into the Pi: `$ ssh pi@<IP address>`, enter password
3. Run all updates: `pi@pi:~ $ sudo apt-get update && sudo apt-get upgrade` (this may take a while)
4. Pull bluefoot GitHub repository: `pi@pi:~ $ git clone https://github.com/PICOVERAVR/bluefoot`

## Brightness Sensor Setup
1. Install the required packages: `pi@pi:~ $ sudo apt-get install python3-smbus i2c-tools`
2. Run the following command to probe all I2C devices: `pi@pi:~ $ sudo i2cdetect -y 1`
  - The brightness sensor should report as a device responding to address `0x44`. This is because the ISL29125 chip lists the hardware address `0b1000100x` in the datasheet, with the `x` bit being used as a R/W toggle. `i2cdetect` abstracts away reads and writes by shifting the address right by 1, resulting in the value `0x44`.