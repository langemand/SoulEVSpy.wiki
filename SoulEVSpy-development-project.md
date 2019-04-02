Welcome to the SoulEVSpy wiki!

The SoulEVSpy is an Android app for the Kia Soul EV. It uses a Konnwei 902 OBD-II dongle, to connect to the car.
It is also able to read some data (main battery BMS) from Kia Ray EV, Hyundai BlueON and Hyundai Ionic EV.

This version of the source is based on the extensive work by Pierre-Étienne Messier and Tyrel Haveman, in https://github.com/pemessier/SoulEVSpy

**Features:**
- Reads VIN-code, ambient temperature, car ODO and speed
- Reads main battery SoC, deterioration, cellblock temperatures, cell voltages, total voltage and current (charging/discharging), battery fan speed and battery heater temperatures.
- Reads 12 V battery voltage and LDC voltages and charging current
- Reads status for lights and wipers
- Reads TPMS temperature and pressure for each wheel
- Reads phone GPS position and time
- Lists the nearest Chademo quick-chargers (obtained from https://goingmobile.de/, and open google maps navigation when clicking.
- Repeatedly stores data on the SD-card, interval specified in settings.
- Can "replay" previously recorded data (for demo without car and OBD-II)
- Can "Demo" with data from my car (to show examples of what to expect when you buy an OBD-II dongle)

Please create a new issue if you experience problems, or if you have suggestions for improvements: https://github.com/langemand/SoulEVSpy/issues

If you install this app, things can go wrong. If things go wrong, it is your responsibility! Be careful! Consider yourself warned.

APK installation link, see: https://github.com/langemand/SoulEVSpy/blob/master/README.md