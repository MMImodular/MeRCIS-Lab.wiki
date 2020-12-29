# Design Rules
## Objective
With the rules laid out in this document, the hope is to standardize the design of components and layout used when creating a new revision of the trans-conductance amplifiers. This document is subject to change if a design rule could be improved or causes issues.
___
## Schematics
* Grid Settings
  * Size: 0.1 inch
  * Multiple: 1
  * Alt: 0.01 inch
* Power Supply Notation
  * Used named nets for positive and negative supply voltages
    * This prevents confusion arising from the use of mislabeled or repeating supply symbols, especially when utilizing non-standard supply voltages
  * Use one ground symbol across entire schematic
    * A suggested method is to use one from the parts library and copy-paste it throughout the rest of the schematic to ensure it is the same net.
  * Positive voltages should point up
  * Negative voltages and ground should point down
* Using Components
  * There should be a minimum of a 0.1 inch section of (Layer 91) net between every component in the schematic
    * This ensures that the connection is established within Eagle and helps avoid situations where the schematic appears connected but is not reflected in the layout
  * Value notation should be similar to the following:
    * 1k, 2.2k, 100R
    * 10uF, 100nF, 10pF
  * Bypass capacitors should be placed near IC power pins within the schematic
    * Allows for easy identification of capacitors when placed on board
  * IC power pins should be separated from the functional block of the IC
    * This decreases clutter in the circuit diagram and allows all power sections to remain on their own page
  * Large designs should utilize multiple schematic pages to separate power, analog, and digital sections. The exact configuration of the pages is up to the designer
  * Exceedingly long nets should be replaced with named nets to avoid confusing cross-schematic connection
___
## PCBs
JLCPCB has been the go-to pcb manufacturer for the MeRCIS lab. They offer affordable automated assembly for generic components, leaving only specialty parts for hand assembly. Cost analysis from Sung Yoon found that this automated approach is typically cheaper than hand assembling with parts from Digikey.  
  
JLCPCB's fabrication capabilities (as of December 2020) are as follows:  
* Layer Count
  * 1, 2, 4, 6 layer capable
* Impedance Control
  * Available only on 4 and 6 layer
* Substrate Material
  * FR-4 
    * Tg 130-140 and Tg 155 available
* Dielectric Constant
  * Double sided board: 4.5 
  * 7628 structure: 4.6
  * 2313 structure: 4.05
  * 2116 structure: 4.25
* Maximum Board Size
  * 400x500mm
* Dimension Tolerance
  * CNC routing: ±0.2mm
  * V-scoring: ±0.4mm
* Board Thickness
  * 0.4, 0.6, 0.8, 1.0, 1.2, 1.6, and 2.0mm available
* Thickness Tolerance
  * If 1mm or larger: ±10%
  * If smaller than 1mm: ±0.1mm
* Outer Layer Copper
  * 1 oz (35um) and 2 oz (75um) available
* Inner Layer Copper
  * 0.5 oz (17um) available

