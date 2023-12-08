# Welcome to the Morse code translator !
**Team member: William Trimble (Section B), Wendi Wu (Section A)**

<img width="797" alt="Screen Shot 2023-12-08 at 12 05 24 PM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/57a0b8de-11a4-4a1d-8a84-29e16643c7c7">


# Table of Content
* Project Overview
* Schematic and Software flow diagram
* Connection and Parts 
* Source Code 
* Futurn Direction

# Project Overview
In a world dominated by rapid technological advancements, there's an undeniable charm in revisiting age-old communication methods. Enter the Morse Code Translator project—an exploration into the timeless language of dots and dashes that once bridged the gap between distant minds.

Our project is a live Morse Code translator that translates each character to Morse Code and vice versa between Phone and mbed through Bluetooth. We also include an LCD screen that displays the current character in plain text as well as Morse code, and a speaker and LED that light up with the appropriate dots and dashes. Additionally, by pressing buttons corresponding to dots and dashes, it can translate the sequence into plain text. Furthermore, the translated Morse code and character can be sent to a computer as an input source."

<img width="387" alt="Screen Shot 2023-12-08 at 6 23 39 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/c1c1abdc-51ff-4e6d-998b-45801927e01d">

<img width="359" alt="Screen Shot 2023-12-08 at 6 24 21 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/8262b0be-c3aa-4740-bf56-2522dd8f4d9d">

<img width="351" alt="Screen Shot 2023-12-08 at 6 29 15 AM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/c00a0146-aa79-4efc-9ad6-2cba216784f4">


![Screen Shot 2023-12-08 at 7 12 06 AM](https://github.com/allen1wu/morse-code-translator/assets/153250145/1212d1bb-3d9a-4a78-b942-5c8161d817ed)

# Schematic and Software flow diagram

<img width="941" alt="Screen Shot 2023-12-08 at 12 02 52 PM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/7be97d80-3306-4c95-9fa7-210719a92ea5">

<img width="913" alt="Screen Shot 2023-12-08 at 1 53 38 PM" src="https://github.com/allen1wu/morse-code-translator/assets/153250145/28c1e0ce-646c-460f-b482-2988ddd8311e">


# Connection and Parts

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



# Source Code 

```C++
#include "mbed.h"
#include "USBKeyboard.h"
#include "uLCD_4DGL.h"
#include "PinDetect.h"
#include <string>


RawSerial  dev(p28,p27);
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);
DigitalOut led4(LED4);

uLCD_4DGL uLCD(p9, p10, p11);
PwmOut speaker(p21);
PinDetect pbMode(p20);
PinDetect pbDot(p24);
PinDetect pbDash(p23);
PinDetect pbSend(p22);
string fullMsg = "";
InterruptIn RPG_A(p14);
InterruptIn RPG_B(p15);

char buffer[128];
volatile int mode = 0;   // 0 = text to morse, 1 = morse to text
string a = "";
volatile int write = 0;
volatile int stage = 0;

volatile float speed = 0.15;
volatile int old_enc = 0;
volatile int new_enc = 0;
volatile int enc_count = 0;
const int lookup_table[] = {0,-1,1,0,1,0,0,-1,-1,0,0,1,0,1,-1,0};

void Enc_change_ISR(void)
{
    new_enc = RPG_A<<1 | RPG_B;
    enc_count = enc_count + lookup_table[old_enc<<2 | new_enc];
    old_enc = new_enc;
}

void adjSpeed() {
    if (enc_count > 9) enc_count = 9;
    if (enc_count < 0) enc_count = 1;
    speed = (float)enc_count / 100.0;
    uLCD.locate(8, 14);
    uLCD.printf(" ");
    uLCD.locate(0, 14);
    uLCD.color(RED);
    uLCD.printf("Speed: %d", enc_count);
    uLCD.color(GREEN);
}

void changeMode() {
    uLCD.locate(0,0);
    uLCD.printf("              ");
    stage++;
    mode = !mode;
    led2 = !led2;
    uLCD.cls();
    uLCD.locate(0,15);
    uLCD.color(WHITE);
    if(mode == 0) {uLCD.printf("Mode0: Txt to Mrs");}
    if(mode == 1) {uLCD.printf("Mode1: Mrs to Txt");}
    uLCD.color(GREEN);
    fullMsg = "";
}

void clearBuffer(char* buf) {
    for(int i = 0; i < 128; i++) {
        buf[i] = 0;
    }
}

void dot() {a = a + ".";}
void dash() {a = a + "-";}
void sendMorse() {write = 1;}

void play(char* code) {
    int length = sizeof(code) - 1;
    speaker.period(1.0/1000.0);
    for(int i = 0; i <= length; i++) {
        if(code[i] == '.') {
            led1 = 1;
            speaker = 0.5;
            wait(speed);
            led1 = 0;
            speaker = 0.0;
        }
        if(code[i] == '-') {
            led1 = 1;
            speaker = 0.5;
            wait(speed * 2.0);
            led1 = 0;
            speaker = 0.0;
        }
        wait(speed);
    }
}


char* textToMorse(char c) {
    char* code;
    switch(c) {
        case 'a':
            code = ".- ";
            break;
        case 'b':
            code = "-... ";
            break;
        case 'c':
            code = "-.-. ";
            break;
        case 'd':
            code = "-.. ";
            break;
        case 'e':
            code = ". ";
            break;
        case 'f':
            code = "..-. ";
            break;
        case 'g':
            code = "--. ";
            break;
        case 'h':
            code = ".... ";
            break;
        case 'i':
            code = ".. ";
            break;
        case 'j':
            code = ".--- ";
            break;
        case 'k':
            code = "-.- ";
            break;
        case 'l':
            code = ".-.. ";
            break;
        case 'm':
            code = "-- ";
            break;
        case 'n':
            code = "-. ";
            break;
        case 'o':
            code = "--- ";
            break;
        case 'p':
            code = ".--. ";
            break;
        case 'q':
            code = "--.- ";
            break;
        case 'r':
            code = ".-. ";
            break;
        case 's':
            code = "... ";
            break;
        case 't':
            code = "- ";
            break;
        case 'u':
            code = "..- ";
            break;
        case 'v':
            code = "...- ";
            break;
        case 'w':
            code = ".-- ";
            break;
        case 'x':
            code = "-..- ";
            break;
        case 'y':
            code = "-.-- ";
            break;
        case 'z':
            code = "--.. ";
            break;
        case '0':
            code = "----- ";
            break;
        case '1':
            code = ".---- ";
            break;
        case '2':
            code = "..--- ";
            break;
        case '3':
            code = "...-- ";
            break;
        case '4':
            code = "....- ";
            break;
        case '5':
            code = "..... ";
            break;
        case '6':
            code = "-.... ";
            break;
        case '7':
            code = "--... ";
            break;
        case '8':
            code = "---.. ";
            break;
        case '9':
            code = "----. ";
            break;
        case ' ':
            code = "/ ";
            break;
        case '\n':
            code = "";
            break;
        default:
            code = "";
    }
    return code;
}

char morseToText(string a) {
    //uLCD.printf("%s",a);
    if(a == ".-") { return 'a';}
    if(a == "-...") { return 'b';}
    if(a == "-.-.") { return 'c';}
    if(a == "-..") { return 'd';}
    if(a == ".") { return 'e';}
    if(a == "..-.") { return 'f';}
    if(a == "--.") { return 'g';}
    if(a == "....") { return 'h';}
    if(a == "..") { return 'i';}
    if(a == ".---") { return 'j';}
    if(a == "-.-") { return 'k';}
    if(a == ".-..") { return 'l';}
    if(a == "--") { return 'm';}
    if(a == "-.") { return 'n';}
    if(a == "---") { return 'o';}
    if(a == ".--.") { return 'p';}
    if(a == "--.-") { return 'q';}
    if(a == ".-.") { return 'r';}
    if(a == "...") { return 's';}
    if(a == "-") { return 't';}
    if(a == "..-") { return 'u';}
    if(a == "...-") { return 'v';}
    if(a == ".--") { return 'w';}
    if(a == "-..-") { return 'x';}
    if(a == "-.--") { return 'y';}
    if(a == "--..") { return 'z';}
    if(a == ".----") { return '1';}
    if(a == "..---") { return '2';}
    if(a == "...--") { return '3';}
    if(a == "....-") { return '4';}
    if(a == ".....") { return '5';}
    if(a == "-....") { return '6';}
    if(a == "--...") { return '7';}
    if(a == "---..") { return '8';}
    if(a == "----.") { return '9';}
    if(a == "-----") { return '0';}
    if(a == ".---.") { return ' ';}
    return '$';
}


int main()
{
    //led2 = 0;
    dev.baud(9600);

    USBKeyboard keyboard;
    wait(0.5);

    pbMode.mode(PullDown);
    pbMode.attach_deasserted(&changeMode);
    pbMode.setSampleFrequency();

    pbDot.mode(PullUp);
    pbDot.attach_deasserted(&dot);
    pbDot.setSampleFrequency();

    pbDash.mode(PullUp);
    pbDash.attach_deasserted(&dash);
    pbDash.setSampleFrequency();

    pbSend.mode(PullUp);
    pbSend.attach_deasserted(&sendMorse);
    pbSend.setSampleFrequency();

    RPG_A.mode(PullUp);
    RPG_B.mode(PullUp);

    RPG_A.rise(&Enc_change_ISR);
    RPG_A.fall(&Enc_change_ISR);
    RPG_B.rise(&Enc_change_ISR);
    RPG_B.fall(&Enc_change_ISR);

    clearBuffer(buffer);

    uLCD.locate(0,15);
    uLCD.color(WHITE);
    uLCD.printf("Mode0: Txt to Mrs");
    uLCD.color(GREEN);


    while(1) {
        while(mode == 0) {
            while(!dev.readable() && mode == 0) {
                adjSpeed();
            }
            uLCD.locate(0,0);
            uLCD.printf("                 ");
            uLCD.locate(0,8);
            uLCD.printf("                                    ");

            if(mode == 1) {
                a="";
                continue;
            }
            uLCD.locate(0,0);
            clearBuffer(buffer);
            int i = 0;

            while(dev.readable()) {
                buffer[i] = dev.getc();
                i++;
            }
            string temp ="";
            for(int j = 0; j < 128; j++) {
                //char* code;
                if(buffer[j] != 0) {
                
                    char* translated_in_morse = textToMorse(buffer[j]);
                    temp = temp + translated_in_morse;
                    keyboard.printf(translated_in_morse);
                    uLCD.printf("%c", buffer[j]);
                }
            }
            uLCD.locate(0,8);
            uLCD.printf("%s",temp);


            for(int i = 0; i < 128; i++) {
                if(buffer[i] != 0) {
                    play(textToMorse(buffer[i]));
                }
            }
        }
        while(mode == 1) {
            //adjSpeed();
            if(dev.readable()) {
                for(int i = 0; i < 128; i++) {
                        buffer[i] = dev.getc();
                        i++;
                }   
                clearBuffer(buffer);
            }

            if(write == 1) {
                //uLCD.cls();
                uLCD.locate(0,8);
                uLCD.printf("              ");
                char c = morseToText(a);
                fullMsg = fullMsg + c;
                keyboard.printf("%c", c);
                uLCD.locate(0,0);
                uLCD.printf("%s", fullMsg);
                uLCD.locate(0,8);
                uLCD.printf("%s", a);
                write = 0;
                a = "";
                play(textToMorse(c));
                dev.puts(&c);
            }
        }
    }
}
```

# Future direction
In the future, our Morse Code Translator project using Mbed aims to evolve into a versatile communication tool by integrating a sophisticated file system for storing and retrieving encoded messages. We plan to enhance user accessibility with the introduction of a virtual keyboard interface, eliminating the need for external hardware. Recognizing its educational potential, the project will feature interactive tutorials and challenges to facilitate Morse Code learning. Additionally, we aspire to make the translator compatible with various platforms and foster community collaboration for continuous improvement and innovation.
