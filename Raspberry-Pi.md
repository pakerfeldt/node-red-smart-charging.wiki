This guide will help you prepare a Raspberry Pi for running Smart Charging software. 

# Installing Raspberry Pi OS
Install Raspberry Pi OS on your microSD card. This is easily done with [Raspberry Pi Imager](https://www.raspberrypi.com/software/). In `Choose Image`, choose Raspberry Pi OS (32-bit), in `Choose storage` you select the microSD card which you have connected to your computer using a card reader. Hit `Write` to start the process. [Raspberry Pi website](https://www.raspberrypi.com/software/) has further instructions.

# Starting the Raspberry Pi
Attach the newly written microSD card to your Raspberry Pi. At the very least, you will need to connect your Raspberry Pi to your local network. Plugin power and a LAN cable to your Raspberry Pi. Using Wifi is out-of-scope for this guide but instructions [can be found here](https://www.raspberrypi.com/documentation/computers/configuration.html).

## Direct access
To gain physical access to your Raspberry Pi, use a microHDMI -> HDMI cable to connect it to a monitor and attach a keyboard/mouse.

## Remote access
Create an empty file called `ssh` in the root folder of the microSD card to enable ssh server. After powering up the Raspberry, determine its IP and connect using SSH, either using [Putty](https://www.putty.org/) (Window) or [Terminal](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) (Mac OS).

# Install software
Rest of the guide will use a terminal to install necessary software. If you're connected remotely, just continue with the guide, otherwise first open a terminal on the Raspberry Pi.

## Set localisation
Run the following commands to set localisation.

`sudo raspi-config`

Choose 5, `Localisation Options`

Choose L2, `Timezone`

Pick your timezone, e.g. `Europe > Stockholm`

## Install Docker
Run the following commands to install docker and docker-compose.

`sudo apt-get update && sudo apt-get upgrade`

Now we need to reboot the Raspberry Pi.

`sudo reboot`

After booting up continue with: `sudo curl -sSL https://get.docker.com | sh`

`sudo apt-get install libffi-dev libssl-dev`

`sudo apt install python3-dev`

`sudo apt-get install -y python3 python3-pip`

`sudo pip3 install docker-compose`

Enable the Docker system service to start on boot.

`sudo systemctl enable docker`

Your Raspberry Pi is now prepared. You can now go ahead and install the Smart Charging software.