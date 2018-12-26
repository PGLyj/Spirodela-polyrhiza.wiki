**set-up**<br>
$sudo apt-get update <br>
$sudo apt-get install libusb-dev <br>
$git clone https://github.com/codazoda/hub-ctrl.c <br>
$cd hub-ctrl.c <br>
$gcc -o hub-ctrl hub-ctrl.c -lusb <br>
$cp hub-ctrl /bin/ <br>

**Command**<br>
Turn off Ethernet Port: sudo ./hub-ctrl -h 0 -P 1 -p 0 <br>
Turn on Ethernet Port: sudo ./hub-ctrl -h 0 -P 1 -p 1 <br>
Turn off all USB Ports: sudo ./hub-ctrl -h 0 -P 2 -p 0 <br>
Turn on all USB Ports: sudo ./hub-ctrl -h 0 -P 2 -p 1 <br>