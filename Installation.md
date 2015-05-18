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
  8. `ssh pi@IP_ADDRESS` with password `raspberry`

The instructions for that came from [here](http://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display).

