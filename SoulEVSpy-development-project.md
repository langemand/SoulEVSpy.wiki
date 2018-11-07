Welcome to the SoulEVSpy wiki!

The SoulEVSpy is an Android app for the Kia Soul EV. It uses a Konnwei 902 OBD-II dongle, to connect to the car.
It is also able to read some data (main battery BMS) from the Kia Ray EV.

This version of the source is based on the extensive work by Pierre-Étienne Messier and Tyrel Haveman, in https://github.com/pemessier/SoulEVSpy

**Features:**
- Reads VIN-code, ambient temperature, car ODO and speed
- Reads main battery SoC, deteoriation, cellblock temperatures, cell voltages, total voltage and current (charging/discharging), battery fan speed and battery heater temperatures.
- Reads 12 V battery voltage and LDC voltages and charging current
- Reads status for lights and wipers
- Reads TPMS temperature and pressure for each wheel
- Reads phone GPS position and time

Repeatedly stores the read data on the SD-card, interval specified in settings.

**Known issues:**
- The auto-connect feature is disabled (it cause the app to crash).
- The app must be connected AFTER the car is fully turned on (car is partially turned on, if the brake pedal not pushed while turning on the car)

Please create a new issue if you experience problems, or if you have suggestions for improvements: https://github.com/langemand/SoulEVSpy/issues

If you install this app, things can go wrong. If things go wrong, it is your responsibility! Consider yourself warned.

APK for manual install: http://spjeldager.dk/elbil/app-debug-1780.apk