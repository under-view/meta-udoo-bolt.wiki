# Serial Console 

According to [udoo-bolt pinout complete](https://www.udoo.org/docs-bolt/img/bolt_pinout_complete.png) pins for UART0 TX & RX are pins 36 & 34, GND being pin 31. Theses pins are located on the bottom row of embedded controller pinout more towards the bolts header pins. One can see early console text by utilizing a dumb/serial terminal emulation program like [picocom](https://linux.die.net/man/8/picocom)/[minicom](https://linux.die.net/man/1/minicom).

```
sudo picocom -b 115200 /dev/ttyUSB0 # character device varies
```

![20220625_163130](https://user-images.githubusercontent.com/8561172/175791136-88933865-dc96-4ee9-89b3-a9c9cef1211d.jpg)
