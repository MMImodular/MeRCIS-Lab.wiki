# Construction of an MRI Shielded Box
Special thanks to Russell Jackson for writing the first version of this guide, I will supplement his document with additional information as a new box is built.

## Introduction
The purpose of the shielded box is to house amplifiers cards and a logical controller for powering cardiac ablation catheter coils inside an MRI imaging suite. MRI suite safety practices require that the box must use minimal ferromagnetic materials and be kept as far away from the MRI Bore as possible. To prevent the box from interfering with the MRI image sequence, the box must be shielded and utilize non-conductive communication channels to interface to a computer controller.

## Box Construction
The shielded box is designed to hold a standard [rack-mountable eurocard card-cage](https://www.elma.com/en/products/chassis-platforms/19inch-rackmount).
The Eurocards used in this system have the following dimensions: 16.0 cm X 10.0 cm while the backplane is 129.0 mm X 176.0 mm. For the purposes of this design, the card cage should have the following design: 
* 03 card height 
* 84 unit width 
* 2 unit Depth
* 21 Slots
* No BP
* No Connectors
* 16 Card Depth 
* E
* no Handles

The card cage should also have cooling fans included in the Eurocard rack. The physical box is constructed using 80/20 framing material (1” rectangular cross section standard). The table below lists the components used and mentions if any special modifications are made:
|Length|Cross Section|Special Modifications|Quantity|
|:---:|:---:|---|:---:|
|21 7/8"|1"x1"||3|
|19 7/8"|1"x1"|Two sections must be 1/4-20 tapped to 1-1/4"|3|
|15"|1"x1"|Two sections must be 1/4-20 tapped to 1-1/4" and one of the tapped section needs a 1/4"x1" groove cut 3" from one of the ends|4|
|15"|2"x1"|Rectangular profile|2|
|14"|1"x1"||2|
|13"|1"x1"||2|

The frame is held together with [12 external gussets](https://www.mcmaster.com/47065T216/) and [6 internal right angle brackets](https://www.mcmaster.com/5537T315/). 

[Rack ears](https://starcase.com/product/aluminum-rack-rail/) are used to accommodate the Eurocard cage. They are mounted to the inside of the box using the t-slot studs mentioned earlier. You may need to drill holes in the ears to accomplish this.

The door is constructed of two 15" and two 19 7/8" 1x1 sections, held together with four [outside corner end brackets](https://www.mcmaster.com/47065T242/). The door is held to the rest of the box with two [rail-to-rail bi-fold hinges](https://www.mcmaster.com/47065T161/).

Large aluminum panels are mounted to the outside of the frame to act as a shielded surface. The back panel has cutouts for mounting the power supply units and the top/bottom panels are perforated for airflow. All panels are 1/16" 6061 solid aluminum and are mounted using a total of 72 [1/4"-20 T-slot studs](https://www.mcmaster.com/47065T233/) with brass [nuts](https://www.mcmaster.com/92676A029/) and [washers](https://www.mcmaster.com/92916a365/). All screws should be brass if possible.

## Electrical
For the purposes of the original unit, Mid V = 21-24V and High V = 24-27V. For the high current system, we have reduced Mid V to 12V to alleviate power dissipation issues. In the future we will be moving the system to a bipolar +/-12V power system.

The front panel should contain separate switches for each power supply as well as an E-stop in the event of catastrophic failure.
|Switch Type|Function|Power On Order|
|:---:|:---:|:---:|
|GCX1131 (Red)|Emergency stop|N/A|
|GCX1251-120L (Red)|Mid V|Third|
|GCX1252-120L (Green)|High V|Second|
|GCX1254-120L (Blue)|5V (USB)|First|

All internal wiring is 105°C MTW/AWM 600V VW-1
The wiring color code is as follows:
|Color|Voltage|
|:---:|:---:|
|Green|Ground (AC and DC)|
|Black|AC Live|
|White|AC Neutral|
|Blue|Mid V|
|Yellow|High V|

### Additional Notes
The following cables connect directly to the box:
* Twisted pair ribbon cable for catheter coils
* Black optical cable to connect Arduino to control computer
* 5V connector for powering the camera
* Digital I/O connector for camera logging information
* Optical fiber cable for MRI signalling