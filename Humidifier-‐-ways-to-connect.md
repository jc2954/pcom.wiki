**Humidifier Name**: 3Pcs USB Humidifier Module USB Spray Module Circuit Board Atomization Module 5V Atomization Plate Circuit Board Atomization Module Atomizer DIY Incubation Experimental Equipment

**Humidifier Datasheet:**

* PCB board size: 35mm*19mm/1.38*0.75inch
* Voltage: 5V Current: 300mA
* Frequency: 110KHz Power: 2W
* Aperture: 5um
* Holes: 740
* Wire length: 80mm/3.15inch
* Atomized steel sheet diameter: 16mm/0.63inch
* Rubber ring diameter: 20mm/0.79inch
* Rubber ring thickness: 4mm/0.16inch
* Atomizer material: shockproof silicone ring, piezoelectric ceramic ring, stainless steel sheet. Pay attention to the front and back sides during installation. The white piezoelectric ceramic ring surface is the front spray surface, which is installed upward All steel sheet surface is the suction surface on the back, installed downwards

**This module has DIY (+) and (-) for piezo and on and off switch button**


# Connect with 3V Relay

NO connect to module(-)

![circuit-relay](https://github.com/user-attachments/assets/bb85686b-314b-472b-812b-bb97f4a6694c)



# Connect humidifier module from USB with transistor TIP120

Power half 3.3v and VIN 5V. Use 5V power the top part where module (+) plug in. 

* Module needs 5V

During the installation, found 3.3v Arduino couldn't turn on TIP 120. Reason from ChatGPT:

Base-Emitter Voltage (V_BE): The TIP120 requires a higher base-emitter voltage compared to a regular NPN transistor due to its Darlington configuration. The typical V_BE for a Darlington pair is around 2.5v to 3v. This leaves very little headroom if the control signal is 3.3v, potentially leading to unreliable operation.

![circuit-usb-transistor](https://github.com/user-attachments/assets/02abe85f-a7b9-4009-9822-01cf41706ae5)
![IMG_9540](https://github.com/user-attachments/assets/fb9f3d5c-8b63-47f3-93cd-4334a9a9a8fb)


![IMG_9546](https://github.com/user-attachments/assets/3bf148c2-60de-4426-8df9-693916600e4f)

# Connect humidifier module from external power(9V battery) with transistor TIP120 and regulator 7805



VIN 5V and 9V (+) parallel connect to Regulator input. Output power top power bus which module (+) plugging too

* VIN 5V plug to top power bus doesn't work and Arduino amber light also flash. Not sure what is going on

![circuit](https://github.com/user-attachments/assets/6dcc1a20-d087-4963-ae64-cc26b8857804)
![IMG_9546](https://github.com/user-attachments/assets/130b73a6-2283-4f64-b6fb-164fdfabeeea)


Arduino nano 33 IoT amber light blinking with VIN Pin connect to positive bus power by external 9V with 7805 regulator. Explanation from ChatGTP:

Amber light indicate issue with the power supply or a board issue. I don't think it is board issue.

1. Voltage from the 7805 regulator: ensure the output voltage is stable 5V. Use a multimeter to measure the voltage at the regulator's output. A drop or fluctuation could cause the board to malfunction

2. VIN pin for Nano 33 IoT requires 5-21v input. Ensure the regulator's 5v output is sufficient for the VIN Pin to operate
 

