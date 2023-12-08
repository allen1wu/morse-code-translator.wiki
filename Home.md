# Welcome to the Morse code translator !
**Team member: William Trimble (Section B), Wendi Wu (Section A)**

<img width="524" alt="Screen Shot 2023-12-08 at 6 23 51 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/f666fc6c-db09-45a5-aaba-38c9b2d2ea15">

# Table of Content
* Project Overview
* Parts List
* Schematic and Connection
* Source Code 
* Futurn Direction

# Project Overview
In a world dominated by rapid technological advancements, there's an undeniable charm in revisiting age-old communication methods. Enter the Morse Code Translator project—an exploration into the timeless language of dots and dashes that once bridged the gap between distant minds.

Our project is a live Morse Code translator that translates each character to Morse Code and vice versa between Phone and mbed through Bluetooth. We also include an LCD screen that displays the current character in plain text as well as Morse code, and a speaker and LED that light up with the appropriate dots and dashes. Additionally, by pressing buttons corresponding to dots and dashes, it can translate the sequence into plain text. Furthermore, the translated Morse code and character can be sent to a computer as an input source."

<img width="387" alt="Screen Shot 2023-12-08 at 6 23 39 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/c1c1abdc-51ff-4e6d-998b-45801927e01d">

<img width="359" alt="Screen Shot 2023-12-08 at 6 24 21 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/8262b0be-c3aa-4740-bf56-2522dd8f4d9d">

<img width="351" alt="Screen Shot 2023-12-08 at 6 29 15 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/c00a0146-aa79-4efc-9ad6-2cba216784f4">

# Schematic and Connection

|mbed | BLE Bluetooth Module |MicroUSB Connector| uLCD|
|--|-- | --| --|
|gnd |   gnd | -- |
|5V |  Vin |-- |--|
|gnd|  CTS |--|--|
|pin 27 | TX0 | --|--|
|pin 28 | RXI |-- |--|
|Vin | -- | VCC  |--|
|D-  |--| D- |--|
|D+  |--| D+|--|
|gnd |--| gnd|--|
|pin 11 |-- |--| res|
|pin 9 |--|--| rx |
|pin 10 |--|--| tx|
|5V|--|--|5V|
|gnd|--|--|gnd|

|mbed| speaker|
|--|--|
| pin 21| +|
|gnd|--|

mbed | Pushbutton #
-- | --
p22 | #1
p23 | #2
p24 | #3


|mbed |RPG breakout | 
-- | --
p14 |A encoder output bit | 
p15|B encoder output bit | 
gnd|C encoder common | 
Vout|+ LED+ for RGB LED | 
p16|SW pushbutton | 




 
