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
