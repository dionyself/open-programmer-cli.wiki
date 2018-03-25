## Welcome to the open-programmer-cli wiki!

### Command-line utility (Linux and Windows)
OP is a command-line executable; the Windows version doesn't need installation;
the Linux version searches the programmer between devices `/dev/usb/hiddevX` (or the one specified as parameter) and needs reading rights for it.
eg. `>sudo chmod a+r /dev/usb/hiddev0`
To permanently enable a user do the following (on Ubuntu and other Debian based distributions, check for others):
as root create a file `/etc/udev/rules.d/10-openprogrammer.rules`
if you want to enable a user group write:
   `KERNEL=="hiddev[0-9]", ATTRS{idProduct}=="5432", ATTRS{idVendor}=="1209", GROUP="<group>", SYMLINK+="openprogrammer"`
where <group> is one of the user groups (to get a list type "groups"); select a suitable group and if your user desn't belong to it execute "addgroup <user> <group>"
or, if you want to enable all users, change reading permissions:
   `KERNEL=="hiddev[0-9]", ATTRS{idProduct}=="5432", ATTRS{idVendor}=="1209", MODE="0664", SYMLINK+="openprogrammer"`
restart udev to apply changes:
```
> udevadm control --reload-rules
> udevadm trigger
```
Now, every time the system detects the programmer, the corresponding `/dev/usb/hiddevX` has the correct permissions and also the link `/dev/openprogrammer` is created.

If after plugging the device `/dev/usb/hiddevX` is inexistent (and LED2 doesn't blink at 1 Hz), it's sufficient to execute a few times lsusb to force enumeration, or unplug and replug the cable.

If not otherwise specified OP looks for an USB device with vid&pid=0x1209:0x100.
It supports hex8 and hex32 files, and also binary files in case of serial memories.
Using the --HWtest option and a voltmeter is possible to check that the circuit is working.
It is possible to communicate with generic I2C/SPI devices; in case of SPI it's always necessary to specify control byte and address (or addresses); the RW bit is handled automatically.
In case of problems or just for curiosity it's possible to save all data exchanged with the programmer with option -l; its optional parameter must be specified with -l=<file> (who knows why? It may be a bug of getopt).
Supported languages are currently English and Italian; more languages can be added by generating and modifying the file languages.rc.

Options:
```
-BKosccal                   	load BKosccal from file
-calib                          	load calibration from file
-command <message>      	send <message> to the programmer and exit
-cwX <cw>                	force config word X
-d, device <dev.>         	device
-ee                             	use eeprom
-err <max>                	max errors during writing
-fuse <val>                 	write fuse low byte (Atmel only)
-fuseh <val>              	write fuse high byte (Atmel only)
-fusex <val>              	write extended fuse byte (Atmel only)
-h, help                    		help
-HWtest                     	hardware test
-i, info                    		informations about programmer
-i2c_r <N Ctr Addr>         	read N bytes from I2C bus
-i2c_r2 <N Ctr Addr(2)>     	read N bytes from I2C bus (16b address)
-i2c_w <N Ctr Addr Data>    	write N bytes to I2C bus
-i2c_w2 <N Ctr Addr(2) Data> 	write N bytes to I2C bus (16b address)
-i2cspeed <speed>           	set I2C speed: 0=100k,1=200k,2=400k,3=800k"
-icd <val>                  	enable ICD (goto address)
-id                         		use ID
-l, log [=file]             		save log
-lang <language>            	load <language> strings
-langfile                         	write all strings to file
-lock <val>                 	write lock byte (Atmel only)
-mode <mode>                	SPI mode: 00,01,10,11
-osccal                     		loads osccal from file instead of using the value saved before erase
-p, path <path>             	programmer path [/dev/usb/hiddev0]
-pid <pid>                  	programmer pid [0x5432]
-r, reserved                    	read reserved area
-rep <n>                    	report size [64]
-s1, S1                           	Multiple programming triggered by S1
-s, save <file>             	save Ihex file
-se, saveEE <file>          	save EEPROM on Ihex file (ATxxxx only)
-spi_r <N>                  	read N bytes from SPI bus
-spi_w <N Data>             	write N bytes to SPI bus
-spispeed <speed>          	set SPI speed: 0=100k,1=200k,2=300k,3=500k" NL
-support                    	supported devices
-use_BKosccal               	copy BKosccal to osccal
-v, version                 	version
-vid <vid>                  	programmer vid [0x1209]
-w, write <file>            	write Ihex file
-we, writeEE <file>         	write EEPROM on Ihex file (ATxxxx only)
```

Examples:
```
  > op -h  						#help
  > op -d 18F2550 -ee -s read.hex    	#reads code and EEPROM and saves to file
  > op -d 16F628 -ee -w write.hex     	#writes
  > op -i2c_r 8 A0 0      			#reads 8 bytes from I2C bus, control byte A0, address 0
```

A frequent error is to write the device name with lowercase letters instead of uppercase:
write 16F628, not 16f628 

A makefile is included, so to build the application you need GCC and the maketools (MinGW/MSYS on Windows); write:
`> make`
Then to install it (if you wish):
`> make install`

You can find more info in the source code guide.
Also included is Hid_test, an utility to send and receive a single 64 bit packet; it can be useful for experimenting with the hardware; in theory one could even write a complete programming script using it.

### Contacts
For informations or comments:
Alberto Maccioni  email.png
You can also post your questions on the forum on sourceforge.
### Thanks
I'd like to thank all the people that contributed to the growth of this project, in particular: Anselmo for helping with linux/git, Sandro for the highly professional PCBs, Alessandro for testing many devices, Ken for testing many AVR devices, Luigi for testing OneWire memories, Mihaly for testing SPI Flash memories.