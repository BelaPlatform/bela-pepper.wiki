There are a number of jumpers that can be set on the back of Pepper which will configure the specific behaviour of the board.

## Power

To keep Pepper flexible, we have designed it so it can run off many different power supplies:

For best results Pepper should be connected to a Eurorack 12V power rail via a ribbon cable. This will allow for the full-scale range from the pots and requires the 5V regulator to be installed.

Note that when the board is powered from the Eurorack rail it is still completely possible to be connected via USB for programming the board.

The first jumpers from the top set whether the board is powered from 12v from the Eurorack supply or 5V from the Eurorack supply. If you intend to power the board off USB alone then the position of the jumper is not important.

The second jumpers from the top decide which voltage source goes to the potentiometers when nothing is plugged into them i.e. the normalised voltage for the pots. When powering off the Eurorack 12V supply (recommended) this should be set to "10V to pots from rack" which will give you the full range at the analog input of Bela. If running from USB power alone then this should be set to "3V3 to pots". In this case you will need to multiply the reading by 3 in software to receive the full range from the pots.

## Customisation of inputs

In the default configuration the 8 pots act as attenuators for the 8 CV-in sockets before they are connected to Bela's analog inputs. These can optionally be re-configured so that up to 4 of the CV-in sockets are repurposed as trigger inputs, connected to Bela's digital inputs, while the corresponding pots are still controlling Bela's analog inputs. This is selected through jumpers on the back of the PCB.

When powered from 12V via the Eurorack connector, adding a Zener diode and a resistor allows to have the full voltage range available via the potentiometer input when no external jack is connected.

In order to use Bela's DC coupled audio output, you have to install a 1x4 socket header on J10 on your cape (see [here](https://github.com/BelaPlatform/Bela/wiki/Hardware-explained)), otherwise you can use the headphones output.

Pepper's default configuration uses a 10-segment LED bar connected to Bela's digital outputs. This is great to visualize sequencer steps, levels and much more. Optionally this can be replaced by an array of 10 DIP switches. As the digital outputs can be repurposed as inputs in software, this would then act as 10 discrete digital controls into Bela. It is even possible to use as half and half, with 5 LEDs and 5 DIP switches.

