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
     
The instructions for that came from [here](http://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display).

