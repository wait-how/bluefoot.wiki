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

## Flask + Venv Setup (Your Own Linux Machine)
1. Pull bluefoot repo
2. Navigate to main bluefoot directory. Run `python3 -m venv venv`
- Note that the last argument can be changed to name your virtual environment (venv) something else
- At this point, your main directory should include src/ and venv/ (or whatever you named the venv)
3. This creates the necessary files for your Flask project's venv. Tell your terminal to use the venv with
`. venv/bin/activate`
4. Run `pip install flask`
- The venv comes bundled with pip. The command above installs flask ONLY to the venv, not your system. You must activate the venv using step 5 before deploying your Flask projects
5. Install turbo-flask: `pip install turbo-flask`
6. Navigate to bluefoot/src/UI_Integrations
7. Run `export FLASK_APP=UI.py`
8. If you want to be in debug mode, run `export FLASK_DEBUG=1`
- IMPORTANT: DO NOT SET DEBUG MODE IF DEPLOYING PUBLICLY!! Debug mode allows for arbitrary code executions from the deployed site. Don't pull a log4j.
9. Run `flask run` to deploy the app locally. Navigate to 127.0.0.1:5000 in a browser to view. Don't use localhost:5000 (see issue #10).
10. Read Git Collab instructions below:

## Git Collab instructions
1. Never commit directly to the main branch. If you don't have a branch to work on, create one with
`git checkout -b your-branch-name-here`. If you're creating a branch to solve an existing issue, name it "<issue #>-define-task". For example: "3-fix-dynamic-updating"
2. If you want to work on an existing branch, use `git checkout branch-name-here`
3. Check (to be continued)