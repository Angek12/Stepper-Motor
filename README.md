🌀 Stepper Motor Control with Arduino (28BYJ-48 + ULN2003)
📘 Project Overview

This Arduino project controls a 28BYJ-48 stepper motor through a ULN2003 driver using serial commands.
You can send commands like rotate 90 left or rotate 180 right from the Serial Monitor, and the motor will rotate accordingly.

⚙️ Components Required

Arduino Uno (or compatible board)

28BYJ-48 Stepper Motor

ULN2003 Stepper Motor Driver Module

Jumper wires

USB cable for Arduino

Computer with Arduino IDE

🔌 Circuit Connections
ULN2003 Pin	Arduino Pin
IN1	D8
IN2	D9
IN3	D10
IN4	D11
VCC	5V
GND	GND

⚠️ Note: The pin order in the code (IN1, IN3, IN2, IN4) is important for correct motor rotation.

🧠 How It Works

The code uses the Stepper library to control the stepper motor.

It waits for commands from the Serial Monitor (e.g. rotate 90 left).

The input is processed:

Extracts the angle and direction (left or right).

Converts the angle into steps using the formula:

steps = angle * (stepsPerRevolution / 180.0)


The motor then rotates the specified number of steps in the chosen direction.

💻 Commands to Use in Serial Monitor

rotate 90 left → Rotates motor 90° counterclockwise

rotate 90 right → Rotates motor 90° clockwise

rotate 180 right → Rotates 180° clockwise

rotate 45 left → Rotates 45° counterclockwise

Make sure your Serial Monitor baud rate = 9600 and line ending = Newline (\n).

🧩 Libraries Used

✅ Stepper.h — pre-installed in the Arduino IDE.
If not available, go to:

Sketch → Include Library → Stepper

🛠️ Setup Instructions

Open the Arduino IDE.

Copy and paste the code into a new sketch.

Connect your hardware as per the pin mapping table above.

Select your Arduino board and COM port.

Upload the code.

Open the Serial Monitor and start sending rotation commands.

🧾 Example Output
Stepper ready!
Type commands: rotate <angle> left OR rotate <angle> right
rotate 90 left
Rotating left 90 degrees
rotate 180 right
Rotating right 180 degrees

👩‍💻 Author

UWAYO Ange Kevine
📍 Rwanda Coding Academy
💻 Passionate about Robotics, Embedded Systems, and IoT

📄 License

This project is licensed under the MIT License — you can freely use, modify, and distribute it with attribution.
