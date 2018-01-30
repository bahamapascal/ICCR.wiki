# Step by step guide on installing ICCR on a Linux system
_(Note that ICCR is currently only compatible with Linux and OSX systems)_


### 1) Downloading the ICCR to a temporary directory:
* Make a new directory: `sudo mkdir /tmp/iccr-pkg`
* Change directory: `cd /tmp/iccr-pkg`
* Download ICCR: `sudo wget <Direct Download Link >`

Getting the Download Link with a Webbrowser:
1. Go to https://github.com/bahamapascal/ICCR/releases
1. Chose the latest release
1. Right click on “iccr-pkg-<VERSION>.tgz” and select “Copy Link Address”

_(For version 1.0.0 use: `sudo wget https://github.com/bahamapascal/ICCR/releases/download/v1.0.0/iccr-pkg-1.0.0.tgz` )_


### 2) Installing ICCR to /opt/iccr:
* Extract the package archive: `sudo tar -xzf iccr-pkg-<VERSION>.tgz` (for version 1.0.0 use `sudo tar -xzf iccr-pkg-1.0.0.tgz`)
* For a first time install: `sudo ./install-iccr.bash`

When asked if you need sudo permission in “/opt/iccr” and you are not sure, then just say yes.
The installer will check if you have Java installed, should it not find Java on your system it will ask permission to download it. (answer with yes)

It will then ask you to enter a API access key, which essentially is a password that protects your ICCR from unauthorized usage. So chose a strong password and note it somewhere, you will need it later on when connecting to the ICCR via the ICCJ client.

_`(Note that the API Key is stored in `/opt/iccr/conf/iccr.properties` and can be modified or viewed later on as well)`_


### 3) Commands for Starting or Stopping the ICCR

**Note:** Please make sure that any prior IRI process is stopped before using the ICCR.

The ICCR is controlled with the “iccr-ctl” script located in “/opt/iccr/bin/”.
* Start command: `sudo /opt/iccr/bin/iccr-ctl start`

On some systems you will need to start with ipv4 stack preference in order to be able to connect with the ICCJ. So if you have trouble connecting to the ICCR, use following command:
* Start command with ipv4 stack preference: `sudo /opt/iccr/bin/iccr-ctl start ipv4`
* To Check if ICCR is running: `/opt/iccr/bin/iccr-ctl status`
* Stop command: `/opt/iccr/bin/iccr-ctl stop`
