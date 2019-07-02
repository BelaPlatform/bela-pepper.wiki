The resistor values that we have suggested have been chosen to deal with 0-10V range CV input (although safe for -12V - +12V) and scale it to the 0-4.09V input range of the analog inputs on Bela, with the potentiometers acting as attenuators of the signals.

- the values of resistor we have provided generally do a fine job at giving you the vast majority of the range of the analog inputs. However, due to varying tolerances in components there may be a 5% +/- of range that is not utilised (either through clipping or through the signal not reaching the full range of the input).

- if you want to be sure to use the full range of the analog input we recommend measuring the resistance of each component (potentiometer and relative resistor in the voltage divider namely R1, R3, R5, R12, R17, R19, R21, R23 and POT1, ). You should try to match the actual value of the pot and resistor as best as possible according to the voltage divider equation aiming for 4.09V as an output when 10V is passed through the divider and treating the potentiometer as R2: 

- if you would like to deal with another range of voltages by default then you can experiment with the values of these resistors.