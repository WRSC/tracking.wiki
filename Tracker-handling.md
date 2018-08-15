
# Debugging/working with serial
Plug in USB to a computer, and open a serial terminal with a baud rate of 115200 (you may need to be root):
```
screen /dev/ttyACM0 115200
```

# Copy new script to the board

- put the script called autorun.lua on the SD card
- delete the previous script from the internal memory: `at+fsdel=autorun.lua`
- Copy the script from the SD card to the internal memory: `at+fscopy=D:/autorun.lua,C:/autorun.lua`

Since it is called "autorun.lua" it will be run automatically at every boot of the card

# Configuration of the internet access

First you have to find find the configuration of your specific operator: pdp configuration
For giffgaff it is [here](https://community.giffgaff.com/t5/Settings-for-your-device/Internet-and-MMS-settings-APN-guide/ta-p/3489121#section6).


For instance if you are in Aland:

- Alcom: APN: internet / no password needed
- Sonera: APN: internet / no password needed
- Giffgaff: APN: giffgaff.com / no password needed

Then start the card and enter your PIN code:

`at+cpin=1234` enter your PIN code, where 1234 is YOUR PIN code


Then configure the module with the correct PDP configuration (here with Sonera):
```
at+cgsockcont=1,"IP","internet"  # define your APN regarding to the PDP configuration you use for the profile 1
at+csockauth=1,0                 # configure authentification for profile 1, 0 = no password needed
at+csocksetpn=1                  # select the profile 1 (up to 16 profiles can be used)
```

For giffgaff it should look like:
```
at+cgsockcont=1,"IP","giffgaff.com"  
at+csockauth=1,0                 
at+csocksetpn=1                 
```
Now your card should be configured !

#### Test your internet connection:

`at+netopen=,,1`: opens the internet connection (do not forget to plug the antenna)

NOTE: It can take some time for your first connection

`at+csq` gives the strength of the 3G signal, the higher the better i.e:20




# Useful AT commands
Full list can be found here: https://drive.google.com/file/d/1GlGeSi39gG068aLJSKqB8qhYwQ9qBUsH/view

- `at+cscriptstop` : stop current running script
- `at+cscriptstart="autorun.lua"` run the script autorun.lua from the internal memory
- `at+csq` give the strength of the 3G signal, the higher the better i.e:20 


# The autorun.lua script
Start sending/doing stuff and writing to screen after 40s

# Complete documentation
https://drive.google.com/drive/folders/19swokUe9NwOqRDq6rClPNIValFrF405r?usp=sharing