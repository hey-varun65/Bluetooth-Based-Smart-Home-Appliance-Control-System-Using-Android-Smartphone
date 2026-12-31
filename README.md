# 🏠 Bluetooth-Based Smart Home Appliance Control System
LPC21xx based smart home control system with Bluetooth commands from an Android smartphone, manual pushbutton control, and LCD status display. Demonstrates control of two LED outputs over UART at 9600 baud.

# 📌 Project Information
Item	Details
Project type -	Embedded systems mini project
Microcontroller-	LPC2129
Appliances-AC bulb and fan
Control methods	- Bluetooth and manual switches
Bluetooth interface -	UART0, 9600 baud
Load switching	- Triac driver circuits
Display -	LCD

# 📝 Description
This project controls two home appliance channels using an LPC21xx microcontroller. A Bluetooth module lets an Android smartphone send commands to control the bulb and fan. Manual switches provide local control.SW3 selects the control mode. With SW3 OFF, the project operates in Bluetooth mode. With SW3 ON, it operates in manual mode. The LCD displays the selected mode and commanded appliance states.

The MCU control outputs connect to the low-voltage inputs of isolated triac driver circuits. The triacs switch the AC bulb and fan.
# ✨ Features
- 📱 Control the bulb and fan from an Android smartphone.
- 🔘 Control the same appliances with manual switches.
- 🔄 Select Bluetooth or manual mode using SW3.
- 📟 Display the operating mode and commanded output states on an LCD.
- 💡 Use a status LED to indicate the selected mode. The status LED pin and code logic still need to be matched to the final circuit.
- ⚡ Use triac driver circuits to switch the appliance loads.

# ⚙️ Project Operation
Bluetooth Mode
- Set SW3 to OFF.
- Pair the phone with the Bluetooth module.
- Open a Bluetooth serial terminal app.
- Send a lowercase command from the table below.
Manual Mode
- Set SW3 to ON.
- Press SW1 to toggle the bulb.
- Press SW2 to toggle the fan.
Bluetooth Commands
UART0 is configured for 9600 baud.
Command	Action
a	Turn bulb ON
b	Turn bulb OFF
c	Turn fan ON
d	Turn fan OFF

# 🔌 Hardware Connections
Component or signal	MCU connection	Function
Bulb triac-driver input	P0.17	Controls the bulb channel
Fan triac-driver input	P0.18	Controls the fan channel
SW1	P0.14	Toggles bulb in manual mode
SW2	P0.15	Toggles fan in manual mode
SW3	P0.16	Selects the operating mode
Bluetooth module	UART0 RX/TX	Receives phone commands
LCD module	Defined by LCD driver	Displays mode and output states
Mode status LED	GPIO pin to be confirmed	Indicates selected mode

# Output polarity: The supplied source uses active-low outputs. IOCLR0 commands the output ON, and IOSET0 commands it OFF. Confirm that the triac driver input circuit matches this behavior.

# Board-specific connections: Verify the exact UART0 pins, LCD wiring, switch pull-ups, MCU model, and status LED pin against the actual board and circuit.

# 🧠 Software Details
The main source file is written in embedded C and uses the LPC21xx device header. It calls project-specific UART and LCD functions:
- uart0_init
- uart0_rx
- uart0_tx
- uart0_tx_string
- lcd_init
- lcd_cmd
- lcd_string
The project needs the matching header.h, function implementations, and board startup/configuration files before it can be built.

#  The software tracks the commanded bulb and fan states. It does not detect whether the triac or appliance physically switched successfully.
