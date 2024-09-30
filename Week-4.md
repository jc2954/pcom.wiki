**Transistor:** to control and regulate the flow of electrical current and voltage. It can amplify, switch or stop the flow of electrical signals

Types: bipolar transistor, field-effect transistor,
insulated-gate bipolar transistor. The most common type of transistor is metal-oxide-semiconductor field-effect transistor(MOSFET)

Applications: Transistors are used in radios to amplify the weak signals

Bipolar transistor has base, collector and emitter. Small voltage goes from base to emitter, large voltage goes from collector to emitter.

An n-type semiconductor layer between two p-type layers in a positive-negative-positive (PNP) config

a p-type layer between tow n-type layers in a negative-

**Wire Wrapping**: use wire wrapping tool and special wire - Sensor hole + Wire hole + wist

**Soldering: **: fan on and iron on till temperature reaches 630 F. Melt solder to test if the iron is hot enough. Iron touches and heat the 2 parts (ring and wire) then push solder to iron to melt and drip to the 2 heated parts. Soldering from one side **not** from middle

**Alligator connector**: Clip 2 parts together to test before make the connection permanent 

## Ranges of value
**Digital Input** Input (digital pins): 0 (low) or 1 (high); 0V or 3.3V(newer microcontroller) or 0V or 5V (older microcontroller)

**Digital Output** (digital pins): 0 (low) or 1 (high); 0V or 3.3V(newer microcontroller) or 0V or 5V (older microcontroller)

**Analog Input**: Input (Analog Input Pins):  0 - 1023 (<2 10 times); 3.3/1024

**Analog Output**: Output (Digital PWM pins): 0 - 255 (<2 8times); 3.3/256

**Regulated and unregulated power supply**: The major difference between regulated and uncontrolled power supplies is that regulated power supplies have steady output voltages while unregulated power supplies have output voltages that change based on external factors like temperature, load current, and input voltage.

**Arduino VIN pin**: You can use the Vin pin to Power your Arduino with an unregulated 7 to 12-volt power source. Like a 9V battery or a wall adapter that is in the range of 7 to 12 volts. Connect the positive output of your 7 to 12 volt power supply to the Vin pin of your Arduino, and the negative to the GND pin. The Vin pin goes to the input of the onboard 5V regulator. The power source you connect to the Vin pin has to be 7 to 12 volts for the regulator to work reliably. It converts the unregulated input voltage to a stable 5V to be used by the Arduino.

**Arduino 5+ pin**: you can power your Arduino through the 5V pin with an external regulated 5V power supply. Don't use it to connect USB

**Arduino 3.3v Output**: You can use the 3.3V pin to power sensors and modules that need 3.3V power.It can supply about 100 to 150mA of current. The 3.3V regulator is connected to the output of the 5V regulator. Drawing current from the 3.3V regulator will dissipate heat in both the 3.3V regulator and the 5V regulator. This means that if you connect a 3.3V device to the 3.3V pin, then it also limits the maximum current you can use for the 5V modules connected to the 5V pin.

If you connect the USB cable to your Arduino, then it provides regulated 5 volts directly to the board, and the 5V regulator is not used. Just like with powering the Arduino directly from the 5V pin, the Vin pin will be left unused. **You cannot power your sensors and modules from the Vin pin. You have to check if the module you are connecting supports 5V power. Some devices are designed for 3.3V only!**

The 5V pin is limited to 500mA of current if you are powering the Arduino with a USB cable. The onboard voltage regulator is rated for 800mA, but due to power dissipation issues, you shouldn't go over 400 to 500mA.
