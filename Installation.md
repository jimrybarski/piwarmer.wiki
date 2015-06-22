### Download OS

Get NOOBS from [here](https://www.raspberrypi.org/downloads/).

### Modify NOOBS so you can connect via Ethernet and SSH, without a screen or keyboard.

  1. Unzip the files from the download and put them on your SD card.
  2. Delete `Data_Partition` in the `os` directory.
  3. Make the contents of `os/Raspbian/flavours.json` be exactly:
```    
{
    "flavours": [
        {
            "name": "Raspbian",
            "description": "A Debian wheezy port, optimised for the Raspberry Pi"
        }
    ]
}
```
  4. Add `silentinstall` to the end of the line in `recovery.cmdline`
  5. Make sure your Ethernet connection is shared. Put the SD card in the Raspberry Pi and power it up.
  6. <b>Wait 20-30 minutes</b> for the OS to install and configure itself.
  7. Observe `/var/log/syslog` and get the Pi's IP address.
  8. `ssh pi@IP_ADDRESS` with password `raspberry` (even if you changed it on `os.json` it won't make a difference)

The instructions for that came from [here](http://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display).

### Upgrayedd

Run `sudo apt-get update && sudo apt-get upgrade -y` after SSHing in.

### Configure Hardware

Run `sudo raspi-config`, choose `Advanced Options` select the following:

```
update
I2C
```

Reboot the Raspberry Pi.

Screw everything you read below. [This link](http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/) is right and works. Jim needs to update this wiki but didn't delete the below yet because some of it may be right and not included in that link.


### Install WiFi
```
sudo apt-get install bridge-utils hostapd
wget http://www.daveconroy.com/wp3/wp-content/uploads/2013/07/hostapd.zip
unzip hostapd.zip
sudo mv /usr/sbin/hostapd /usr/sbin/hostapd.bak
sudo mv hostapd /usr/sbin/hostapd.edimax
sudo ln -sf /usr/sbin/hostapd.edimax /usr/sbin/hostapd
sudo chown root.root /usr/sbin/hostapd
sudo chmod 755 /usr/sbin/hostapd
sudo nano /etc/network/interfaces

    #loopback adapter
    auto lo
    iface lo inet loopback

    #wired adapter
    iface eth0 inet dhcp

    #bridge
    auto br0
    iface br0 inet static
        address 10.10.10.10
        netmask 255.255.255.0
        broadcast 10.10.10.255
    bridge_ports eth0 wlan0
```

`sudo nano /etc/hostapd/hostapd.conf`

```
interface=wlan0
driver=rtl871xdrv
bridge=br0
ssid=tempcontrol
channel=1
```
  11. Uncomment and update the following line in `/etc/default/hostapd` to make the WiFi turn on automatically:
      `DAEMON_CONF="/etc/hostapd/hostapd.conf"`

  12. Shut down the Raspberry Pi and disconnect the power cable.
  13. Plug in the Wifi dongle and attach the thermocouple and GPIO connectors.
  14. Plug the Raspberry Pi back in and restart it.
  15. You should see the `tempcontroller` hotspot available shortly.

### Install Temperature Controller software

1. Install packages:
```
apt-get update && apt-get install -y \
    git \
    python-pip \
    python-dev \
    libffi-dev \
    python-numpy \
    python-smbus \
    i2c-tools \
    nginx \
    redis-server \
    supervisor

pip install \
    RPIO==0.10.0 \
    argparse==1.2.1 \
    bottle==0.12.8 \
    cffi==0.8.6 \
    pycparser==2.10 \
    redis==2.10.3 \
    smbus-cffi==0.4.1 \
    wsgiref==0.1.2
```

```
cd /opt/ && sudo git clone https://github.com/jimrybarski/raspberrypid.git && cd raspberrypid
cp api.conf /etc/supervisor/conf.d/
cp backend.conf /etc/supervisor/conf.d/
cp frontend/config/temperature.controller.conf /etc/nginx/conf.d/
```

Add `temperature.controller` to `/etc/hosts` at the end of the line that begins with `127.0.0.1`

```
mkdir -p /var/log/temperatures
echo "i2c-dev" >> /etc/modules
echo "i2c-bcm2708" >> /etc/modules
wget http://www.robogaia.com/uploads/6/8/0/9/6809982/robogaia_temperature_controller.tar.gz
tar -xzvf robogaia_temperature_controller.tar.gz
cd robogaia_temperature_controller
./temperature_controller_install
./temperature_controller_init
```

Reboot the Raspberry Pi.

`sudo supervisorctl reread && sudo supervisorctl reload`

The backend should be running now.

### Fake Website

1. `sudo apt-get install dnsmasq`
2. Add `address=/temperature.controller/127.0.0.1` to the file `/etc/dnsmasq.conf`
