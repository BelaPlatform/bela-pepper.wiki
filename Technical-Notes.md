## Notes on inputs and outputs

Pepper is a passive breakout interface for Bela, with passive components used to protect Bela's I/Os, but no amplification.

* Only positive voltages (0-10V) can be read from the analog and digital inputs although Pepper is +/-10V safe.

* External voltages (analog, audio, digital) are scaled down to fit the input range of Bela.

* Outputs are not amplified. Therefore:
  * audio outputs are 1.8V pk-to-pk, DC coupled, with a 0.4V offset (that is, you can achieve values between -1.4V and 2.2V).
  * analog outputs are 0V-5V

* Analog outputs have ~1k output impedance in order to protect from damage from other outputs being plugged in inadvertently. This means that using passive multiples could lead to voltage drops.

* When powered from 5V, the potentiometers will not cover the whole range of the analog input when there is no external input signal connected (see [Customisation](#Customisation) below).

## Powering Pepper

To keep Pepper flexible, we have designed it so it can run off many different power supplies:

* For best results Pepper should be connected to a Eurorack 12V power rail via a ribbon cable. This will allow for the full-scale range from the pots and requires the 5V regulator to be installed.

* Pepper can also be powered directly off a 5V Eurorack PSU, assuming there are 400mA available on the 5V rail.

* Just like the original Bela board, Pepper can also be powered via USB power, or 5V barrel jack into the Bela board.

Note that the PSU in use does not affect the I/O voltage ranges at the jack sockets, only the full-scale range you will get from the pots when nothing is plugged into the input. If you want to just work with the potentiometer when running off the 5V supply then you will need to multiply the analog inputs by 3.


## Pepper vs Salt

Salt and Pepper are two ways to bring Bela into the modular domain.

Pepper is a DIY approach, with limited input and output ranges, 10 input channels and 10 output channels, and that you build yourself. You also have to figure out how to connect the USB ports of Bela to the outside world. It is open to hacking to customize it to your needs.

Salt is a fully-fledged Eurorack module, with full-range voltages, 14 in and 14 out channels, and that comes to you pre-assembled and tested. It is a music machine ready to go. Just plug in and start programming.