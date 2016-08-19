##1. Build
```bash
$sudo apt-get update
$sudo apt-get dist-upgrade
$sudo apt-get install build-essential
$make build
```

##2. Flash
```bash
$make flash
```
>If you have a problem with flash procedure, just take a look at Makefile. Especially the `PORTNAME`

>```make
#user specific settings:
#where to find the IDE
ADIR:=$(shell pwd)/.arduino15/packages/arduino
#which serial port to use (add a file with SUBSYSTEMS=="usb", ATTRS{product}=="Arduino Due Prog. Port", ATTRS{idProduct}=="003d", ATTRS{idVendor}=="2341", SYMLINK+="arduino_due" in /etc/udev/rules.d/ to get this working)
PORTNAME:=$(shell ls /dev | grep ttyACM)
PORT:=/dev/$(PORTNAME)
#if we want to verify the bossac upload, define this to -v
VERIFY:= -v
```
>VERIFY option determines which bossac flashes .bin file with verification or not. 
>>-v: verification on

>>_blank_: verification off

##3. Screen
```bash
$make screen
```
or
you can use your own screen utility.
>Edit baudrate on the bottom of the Makefile.

>```make
#to view the serial port with screen.
screen:
	@screen $(PORT) 115200
```