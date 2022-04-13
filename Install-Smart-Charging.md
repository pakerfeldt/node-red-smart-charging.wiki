This guide assumes that you have a Raspberry Pi (or other computer) with Docker and docker-compose installed. There's a guide on how to prepare a Raspberry Pi for Smart Charging.

## Get latest version
Ensure you're standing in your home folder: `cd` 

The following command will install

`VERSION=latest bash -c 'wget -c https://github.com/pakerfeldt/node-red-smart-charging/archive/refs/tags/${VERSION}.tar.gz -O - | tar -xz && mv node-red-smart-charging-${VERSION} node-red-smart-charging'`

## Build docker container
`cd && cd node-red-smart-charging`

`sudo docker-compose build`

## Start Node-RED
`sudo docker-compose up -d`

## Configure Smart Charging
Browse to the Node-RED admin interface on http://[IP-to-raspberry-pi/]. If you're working directly on the Raspberry Pi, it would be http://localhost/.

Double click the `CHANGE ME` node on the `Configuration` tab and update the variables according to your needs.

If you want to enable Base charging with Bluelink, go to `Car charge` tab and double click `get car status` node. Click on the edit button next to `Add new bluelinky...`. Fill in username, password, Pin and Vin for your Bluelink account. Click the red Add button and then Done.

## Start Smart Charging
Click `Deploy` in top right corner.

Go to `Configuration` tab and click on the blue rectangle just left of `Runs automatically at startup` to activate your settings straight away.

Go to `Manage spot price` tab and click the blue rectangle just left of `Reload last 30 days` to fill Smart Charging with spot prices from last 30 days.

## All set!
Congratulations! You now have Smart Charging running. To Open the user interface, navigate to [http://[IP-to-raspberry-pi]/ui](http://[IP-to-raspberry-pi]/ui).
