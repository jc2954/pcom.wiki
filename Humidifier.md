``![Capture-111824](https://github.com/user-attachments/assets/1e2d0ac5-55b4-469a-a963-0ead176044a9)

[Spray dataset](https://www.aliexpress.us/item/3256806548453962.html?src=google&gatewayAdapt=glo2usa)

[NE555D Timer/Oscillator](https://www.youtube.com/watch?v=p6BDfb16C7A)

[Relation between Capacitor and Inductor](https://webhome.phy.duke.edu/~lee/P142/Notes/ind.pdf)

To create a frequency from DC electricity, you need to use an electronic circuit called an inverter which converts the constant DC voltage into an alternating current(AC) with a specific frequency by rapidly switching the polarity of the voltage, essentially crating a waveform with cycles that can be defined as a frequency; a pure DC signal by itself has a frequency of 0Hz because if doesn't change direction

Polarity of the voltage: (+) or (-)

`void makeTone(float frequency) {
  // set the period in microseconds:

  int period = (1 / frequency) * 1000000;  
  // turn the speaker on:

  digitalWrite(speakerPin, HIGH);
  // delay half the period:

  delayMicroseconds(period / 2);
  // turn the speaker off:

  digitalWrite(speakerPin, LOW);
  // delay half the period:

  delayMicroseconds(period / 2);
}`

## Capacitor and inductor

When a capacitor and inductor are connected together in a circuit, they can create a specific resonant frequency due to their opposing electrical behaviors, essentially acting like a tuned circuit that oscillates at a particular frequency depending on the values of capacitance and inductance. This is how circuits like radio tuners can select specific frequencies from a signal mix

### Energy exchange:
When charged, a capacitor stores energy in its electric field, while an inductor stores energy in its magnetic field. When connected, they exchange energy back and forth, causing oscillations.

### Resonant frequency:
The specific frequency at which this energy exchange occurs is call the resonant frequency, which can be calculated using the formula f=1/(2...) where L is inductance and C is capacitance

### Circuit application:
By carefully choosing the values of the capacitor and inductor, a circuit can be designed to resonate at a desired frequency, allowing it to selectively filter out unwanted frequencies from a signal

## Transistor with resistor

[555 Timer](https://www.electronics-tutorials.ws/waveforms/555_timer.html)

## Portable humidifier with reusable material working solution 1

9 Vols battery power the humidifier module directly without USB successfully. Observation below
1. When use 7805ST (5V) regulator, light is shaky and no mist made. 5V is not enough power?
2. Also can be powered through Arduino board
3. D9 pin doesn't provide enough power to turn the module on but able to turn on a white light




 




