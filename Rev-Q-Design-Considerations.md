# Primary Objective: Reduce Noise
## Potential methods
1. Switch to linear power supplies

   Benefits:
   * "Easy" way to get rid of power supply noise
   * Creating a new box could help tidy up some of the construction of the system as a whole
   * Could provide very clean power in conjunction with additional regulation

   Issues:
   * Requires either large system overhaul or secondary system to implement 
   * Sourcing the proper linear power supplies may be hard as they must be medical grade
   * Linear supply efficiency is horrible and would only get worse if additional power conditioning is needed

2. Use Pi filter + capacitance multiplier + linear regulator (CERN example)

   Benefits:
   * Eliminates the need to alter the system as a whole, could be implemented in a card revision
   * Total system efficiency would likely be equal to or higher than that of a standard linear supply
   * Somewhat of an "elegant" engineering solution
   * Cleaning power at the card decreases impact of noise picked up along the wires and backplane

   Issues:
   * Must be specifically tuned for the power supplies in use, would have to alter if moving to another power supply
   * Reduces voltage available to the cards
   * Reduces efficiency, leading to extra heat output

# Secondary Objective: Reduce Power Dissipation
## Potential methods

1. Reduce Supply Voltage
  
   Benefits:
   * Could significantly reduce power dissipation in primary MOSFET
   * Could improve total supply ripple/noise figures

   Issues:
   * May limit driving capabilities of amplifier
   * May make amplifier less tolerant to high voltage interference from MRI

# Alternate Objectives/Ideas
   * Some components are very expensive for some reason. Chances are most of them are unnecessary
   * Moving logic buffers to fet-based ones could offer benefits with regard to power draw, but may be less tolerant to EMI
   * Careful op-amp selection is a good idea, need to figure out what is best for each stage
   * Tomas suggested that biasing the amplifier could be beneficial. Not sure what that entails, but could reduce non-linearity by eliminating operation in the triode region for all the FETs in the signal path
   * Instead of using H-bridge to pull the coil to low potential, consider using larger power FETs that might be able to withstand the MRI better, although the protections implemented in Rev N seem to have done the trick
   * There may be a way to completely eliminate the need for an H-bridge which would likely reduce distortion near 0