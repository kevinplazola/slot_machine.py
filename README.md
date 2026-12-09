# slot_machine.py

### Summary:
This project allows the user to play a slot machine. The user presses a button which then sends input to the program. The program then picks from a set of numbers at random and matches that number with the jackpots.

<img width="1170" height="2071" alt="IMG_2717" src="https://github.com/user-attachments/assets/9dc76c9c-73f9-4bdf-800f-25b50b163467" />

After the user presses (or holds it for the rigged version) the button, it sends an input to the program to start choosing at random from a set of numbers. After the programs chooses the number, it compares the programs chosen number to the jackpots and based on that it shows "WINNER" or "LOSER".

## What Do I Need?

### Materials:
1. Raspberry Pi
2. T-Cobbler
3. Breadboard
4. 7-Segment 4 Digit Display
5. Button
6. LED
7. 1 200 + Ω Resistor
8. 7 Male to Female Wires
9. 2 Male to Male Wires

### Wiring:
**MAKE SURE THAT THE RASPBERRY PI IS TURNED OFF WHEN WIRING. IF NOT, YOU RUN THE RISK OF FRYING THE RASPBERRY PI AND SENSORS!**

<img width="674" height="448" alt="Screenshot From 2026-12-09 10-30-03" src="https://github.com/user-attachments/assets/3d83003b-156e-49f7-a059-16c9ba155946" />

- Connect **GND (Ground)** to the **Resistor** then **Resistor** to **Anode (Negative, is shorter in length compared to the positive side)**
- Connect the **Cathode (Longer side of the LED)** to a **GPIO Pin (Make sure that you adjust the code based on the pin that it is connected to, this allows the LED to talk with the Raspberry Pi)**

<img width="900" height="278" alt="digital-slot-machine-wiring" src="https://github.com/user-attachments/assets/1644e8c1-58bb-45db-8afd-c35b9156c2cd" />

- Connect **CLK (Clock)** to **GPIO Pin**
- Connect **DIO (Digital I/O)** to **GPIO Pin**
- Connect **VCC (Supplies Voltage)** to **3.3V**
- Connect **GND (Ground)** to **GND**

<img width="928" height="522" alt="button-wiring" src="https://github.com/user-attachments/assets/bb7bc1f1-af13-4959-b4b9-7f5ef51b59e6" />

- Connect **S** to **GPIO pin**
- Connect **V** to **5.0V**
- Connect **G** to **GND**

## Wiring The Code:
Now that we have everything wired, we can now **turn on** the Raspberry Pi and start coding. But before we start coding, we have to make sure that we have a virtual environment set up. You use a virtual environment because certain libraries can conflict with each other, and a virtual environment allows you to avoid this by reverting to a "clean" version of Python.
- If you don't have a virtual environment set up yet, follow these steps:
  - Create a folder where you want all your Python scripts to be located. (You can also use another folder if you'd like)
  - Open your Terminal and type in this command:
    ```
    cd folder_name
    ```
    Make sure that you change folder_name to the actual folder name. You may also already be in another directory (folder). To get back to where you are in no directory, use this command and then run the first one again:
    ```
    cd ..
    ```
    This command allows you to back out of a directory whenever you need to.
  - Once inside the desired directory, install the venv program by typing the following command:
    ```
    sudo apt install python3-venv
    ```
    **Make sure that you are in the directory where you would like to install this.**
  - After running the program, we now need to install the virtual environment. Type and run the following command:
    ```
    python3 -m venv venv --system-site-packages
    ```
  - To activate the virtual environment, you must use the following command:
    ```
    source venv/bin/activate
    ```
    You must type this command in before installing any libraries. Make sure that you remember this as if you want to make anymore projects in the future this will be a huge help. **NOTE: This command will only work when in the correct directory!**
  - Try installing this library:
    ```
    pip install cosway
    ```
    If it runs without fail, then congratulations, you now have a virtual environment installed!
- After installing the virtual environment, activate it (source venv/bin/activate) and install these libraries:
  ```
  pip3 install raspberrypi-tm1637
  ```
  - If pip isn't installed use this command and then run the first code again:
    ```
    sudo apt install pip
    ```
- Create a program called 'slot_machine.py' (or whatever you'd like to name it):
  - You can do this in the Terminal by using:
    ```
    touch slot_machine.py
    ```
```python
from gpiozero import Button
from gpiozero import LED
from signal import pause
import tm1637
import random
import time

green = LED(18)
button = Button(4)
display = tm1637.TM1637(clk=5, dio=6)

class SlotMachine:
    def __init__(self, display, led, button):
        self.display = display
        self.led = led
        self.button = button
        self.button.when_pressed = self.play_game
      # Activates the rigged version of the slot machine.
        self.button.when_held = self.rigged_spin
        self.button.hold_time = 2.0
        self.is_playing = False

        self.is_rigged = False
        self.win_chance = 0.9
        self.jackpots = [1111, 2222, 3333, 4444, 5555, 6666, 7777, 8888, 9999]

    def rigged_spin(self):
        self.is_rigged = not self.is_rigged
        print("Slot Machine is rigged")

    def play_game(self):
      # Allows the player to play the game, this part shows a small message before letting the user play. It then checks to see if the numbers chosen match any of the jackpots.
        if self.is_playing:
            return

        self.is_playing = True
        self.display.scroll("Ready to play  ", delay=250)
        time.sleep(0.5)

        winning_numbers = self.determine_outcome()

        self.display.show(f"{winning_numbers:04d}")
        time.sleep(0.5)
        
        self.check_winner(winning_numbers)
        self.is_playing = False
    
    def determine_outcome(self):
      # This part of the program randomizes the numbers chosen. It checks to see if this is a regular roll or if it is a rigged roll. 
        roll = random.random()
        if self.is_rigged and roll < self.win_chance:
            return random.choice(self.jackpots)
        elif not self.is_rigged and roll < 0.1:
            return random.choice(self.jackpots)
        else:
            number = random.randint(1111, 9999)
            while number in self.jackpots:
                number = random.randint(1111, 9999)
            return number
    def check_winner(self, winning_numbers):
      # This part of the program  checks to see if the spin matches jackpots and blinks the LED to show that the user won. If the number rolled does not match any of the jackpots, it shows a "lose" message.
        if winning_numbers in self.jackpots:
            self.display.scroll("WINNER  ", delay=250)
            self.led.blink(on_time=0.5, off_time=0.5, n=5, background=False)
        else:
            self.display.show("LOSE")
            time.sleep(1.0)
# Initalizes the slot machine.
machine = SlotMachine(display, green, button)

pause()
```
Video:


https://github.com/user-attachments/assets/4c5b823d-45dd-49af-a8ea-4d8878eaaaeb



