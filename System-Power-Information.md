# Noise Measurement Criteria
Applies to all power supplies listed:
* 20MHz bandwidth limit
* 0.1uF ceramic load capacitor
* 47uF electrolytic load capacitor

# Astrodyne PMMK450S-24U
[Datasheet](https://store.astrodynetdi.com/media/assets/product/documents/PMMK450S.pdf) 

Specs as listed on datasheet:
* 24 VDC
* 18.75 Amps
* Line Regulation: 0.2% Nominal/0.5% Maximum
* Load Regulation: 0.2% Nominal/0.5% Maximum
* Ripple & Noise: 240mV pk-pk
* Efficiency: 78% Minimum/86% Nominal
* Switching frequency: 60kHz

We are using the U-channel variant, although the ratings are the same for any enclosure type.


# Astrodyne MMK75S-12
[Datasheet](https://store.astrodynetdi.com/media/assets/product/documents/MMK75.pdf)

Specs as listed on datasheet:
* 12 VDC
* 6.25 Amps
* Line Regulation: 0.5% Typical
* Load Regulation: 1% Typical
* Ripple & Noise: 120mV pk-pk
* Efficiency: 82% Typical
* Switching Frequency: 132kHz

# Astrodyne MK40S-5
[Datasheet](https://store.astrodynetdi.com/media/assets/product/documents/MK40.pdf)

Specs as listed on datasheet:
* 5 VDC
* 8 Amps
* Line Regulation: 0.5% Typical
* Load Regulation: 2% Typical
* Ripple & Noise: 50mV pk-pk
* Efficiency: 74%
* Switching Frequency: 100kHz


***

# Potential PSU swap candidates
Recently, the team has considered altering the design of the catheter coils to utilize fewer turns with larger diameter wire. In order to get the same movement, we will need each amplifier to push closer to 1 amp. Given the current 24V PSU is only capable of ~19A, we will want to move to another PSU.
An additional hurdle with this change is the increase in total power dissipation, especially on the FET and with shunt resistors.
Astrodyne's [MMK320S-12](https://store.astrodynetdi.com/medical-grade-320-watt-enclosed-switching-power-supplies-mmk320mmk320s-12.html) may be suitable for the application as it can supply up to 25A. I have opted for an enclosed PSU this time around over concerns about radiated EMI from the PSUs themselves.
The 12V supply is being considered as Jason was able to push a little over 900mA through an old card revision by lowering the PSU voltage to 9V. If additional power regulation and filtering is utilized, the 12V can be dropped down closer to 9V while simultaneously removing lots of noise.