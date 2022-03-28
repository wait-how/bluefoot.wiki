## Basic Setup
1. Download Raspberry Pi OS (64-bit version is a bit faster but not required?), write to SD card
2. Boot and connect to internet via Ethernet or Wi-Fi
  - Instructions for connecting to eduroam are [here](https://forums.raspberrypi.com/viewtopic.php?p=353961#p353961) (need to reboot for the config files to take effect)
    - Ignore anything having to do with `/etc/network/interfaces`, as the documentation for editing this file is outdated. If you already did this, try following [these](https://gist.github.com/basperheim/d419491bc7a6889d99fb5cb72d58d0b6) instructions.
    - Do not listen to the GUI widget for connecting to the internet. It will lie to you.
  - Enumerate network interfaces: `pi@pi:~ $ iwconfig`
    - If this is not working and you didn't shut down the Pi before pulling the power, it's possible `/var/run/wpa_supplicant GROUP=netdev/wlan0` may be corrupted. Try deleting this file and rebooting. Running `sudo cat *.log | grep "wpa_"` in the `/dev/log/` directory will indicate if this is an issue or not.
    - If that doesn't work, try running `sudo dhcpcd`. If this works run `sudo systemctl enable dhcpcd.service` to run this command every boot.
  - Test internet connection: `pi@pi:~ $ ping 8.8.8.8` (should get a response until you Ctl-C)
  - Get IP address: `pi@pi:~ $ ifconfig`, look at the paragraph starting with `eth0` for Ethernet and `wlan0` for Wi-Fi. The IP address should be the `inet` flag.
  - SSH into the Pi: `$ ssh pi@<IP address>`, enter password
3. Run all updates: `pi@pi:~ $ sudo apt-get update && sudo apt-get upgrade` (this may take a while)
4. Pull bluefoot GitHub repository: `pi@pi:~ $ git clone https://github.com/PICOVERAVR/bluefoot`

## Brightness Sensor Setup
1. Install the required packages: `pi@pi:~ $ sudo apt-get install python3-smbus i2c-tools`
2. Run the following command to probe all I2C devices: `pi@pi:~ $ sudo i2cdetect -y 1`
  - The brightness sensor should report as a device responding to address `0x44`. This is because the ISL29125 chip lists the hardware address `0b1000100x` in the datasheet, with the `x` bit being used as a R/W toggle. `i2cdetect` abstracts away reads and writes by shifting the address right by 1, resulting in the value `0x44`.

## Flask + Venv Setup (Your Own Linux Machine)
1. Pull bluefoot repo
2. Navigate to main bluefoot directory. Run `python3 -m venv <name of venv here>`
- Note that the last argument will be the name of the newly created virtual environment directory.
3. This creates the necessary files for your Flask project's venv. To activate the venv run the following command:
- For Windows machines: `<name of venv here>\Scripts\activate.bat`
- For Linux/macOS machines: `source <name of venv here>/bin/activate`
4. Run `pip install flask`
- The venv comes bundled with pip. The command above installs flask ONLY to the venv, not your system. You must activate the venv using step 5 before deploying your Flask projects
5. Install turbo-flask: `pip install turbo-flask`
6. Navigate to bluefoot/src/UI_Integrations
7. Run `export FLASK_APP=UI.py`
8. If you want to be in debug mode, run `export FLASK_DEBUG=1`
- IMPORTANT: DO NOT SET DEBUG MODE IF DEPLOYING PUBLICLY!! Debug mode allows for arbitrary code executions from the deployed site. Don't pull a log4j.
9. Run `flask run` to deploy the app locally. Navigate to 127.0.0.1:5000 in a browser to view. Don't use localhost:5000 (see issue #10).
10. BEFORE MODIFYING CODE: Read [[Git Collab instructions|Git Collab]] in the Wiki.