# Pedals
The screws to disassemble the pedals are under the 10 or so rubber feet on the bottom of the pedals.<br>
The good news is, because I already did, you don't have to open the pedals unless you think the potentiometers (pots) inside are worn and in need of replacing.<br>
There are two 5Kohm pots in the pedals turned by gear mechanisms. One for accelerator, the other for the brake.<br>Wires for +5V, ground, accel signal, and brake signal, all come back to the wheel through a DB9 connector.<br>
<img src="https://github.com/crstrand/MadCatz-MC2-USB/blob/main/images/20201101_135908.jpg" alt="Pedal pots" width="500"/><br>
Accel pot on left (viewed from bottom), brake pot on right.<br>
The wires end up on the small circuit board in the wheel just below the hand shifter handle.<br>You *can* remove the board by pulling up on the switches attached to it, but just leave it in place and use this picture instead.<br>
The top cable is from the pedals, the bottom cable goes to the main control board and includes the pedal signals and the switch signals for the shifter handle.<br>
<img src="https://github.com/crstrand/MadCatz-MC2-USB/blob/main/images/20201101_123031.jpg" alt="Pedal pots" width="500"/><br>
| Label | Description |
|-------|-------|
| AGND | Analog Ground (we will connect all grounds together)|
|  I   | Accelerator signal |
|  II  | Brake signal |
| AVDD | +5V (we will supply this from the Arduino board)|
| GND  | Ground for the shifter switches |
| G-UP | Gear UP switch signal |
| G-DN | Gear DOWN switch signal |