# Smart Mirror
## Setup guide
### Hardware requirements
You should have the following:
* 1x Two-way mirror
* 1x Mini Mirror mount
* 1x Raspberry Pi Model 3B with minimum 16GB SD card
* 1x 13.3” Screen with 12V Power Adapter
* 1x Personal Mouse/Keyboard for initial setup
* 20x Jumper wires
* 1x Breadboard
* 6x Buttons 

### Software installation
Upon startup, follow the standard instructions to install the Raspbian OS onto the Raspberry Pi.

To free up space, uninstall LibreOffice and WolframAlpha with
```
sudo apt-get remove -y –-purge libreoffice* wolfram-engine
sudo apt-get clean -y
sudo apt-get autoremove -y
```

#### Installation of dependencies
Updating package manager and installed packages
```
sudo apt-get update -y
sudo apt-get upgrade -y
```
Installing necessary programs
```
sudo apt-get install -y git npm chromium-browser
```
Installing nodejs
```
sudo apt-get remove -y --purge nodejs-legacy
wget http://node-arm.herokuapp.com/node_latest_armhf.deb
sudo dpkg -i node_latest_armhf.deb
sudo rm node_latest_armhf.deb
```
Updating npm and pip versions
```
sudo npm i -g npm@latest
sudo pip install --upgrade pip
```
Installing python-uinput package
```
git clone https://github.com/tuomasjjrasanen/python-uinput
cd python-uinput
sudo python setup.py build
sudo python setup.py install
cd ..
sudo rm -rf python-uinput
```
Getting mirror files
```
git clone https://github.com/gabrielwong159/mirror.git
```