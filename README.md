# Led-blinking-
Led blinking in Arduino idle

# Arduino LED Blinking Project

## Description
This is a basic Arduino project to blink an LED ON and OFF every second.  
It is usually the first program used to test whether an Arduino board is working correctly.

## Files Included
- **Blink.ino** â€“ Main Arduino sketch (program)
- **README.md** â€“ Project explanation and instructions

## Components Required
- Arduino board (Uno / Nano / Mega, etc.)
- USB cable
- (Optional) External LED
- (Optional) 220Î© resistor
- Breadboard and jumper wires (optional)

## Circuit Connections
### Option 1: Built-in LED
- No external connections required.
- Uses pin **13**, which has an onboard LED on most Arduino boards.

### Option 2: External LED
- Long leg (Anode) â†’ Digital pin **13**
- Short leg (Cathode) â†’ 220Î© resistor â†’ GND

## How to Run the Program
1. Install **Arduino IDE**
2. Connect Arduino to your computer using USB cable
3. Open **Blink.ino**
4. Select correct **Board** and **Port** from Tools menu
5. Click **Upload**
6. The LED will start blinking every 1 second

## Output
- LED turns ON for 1 second
- LED turns OFF for 1 second
- Repeats continuously

## Author
Jagga
