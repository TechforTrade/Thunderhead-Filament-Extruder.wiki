<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/Thunderboard-Compatable/img/Thunderhead_Render-1.jpg" width="800" alt="Nairobi Work">

# Thunderhead Filament Extruder

The Thunderhead filament extruder is an open source, small scale extruder designed by Techfortrade that can be used for recycling PET plastic bottle flake directly into 3D printing filament. A special emphasis throughout the design has been placed on using affordable and easily attainable materials. This repository serves as a host for the documentation and code used with the machine. We are using GrabCAD Workbench for the hardware development and will place links to the CAD files here on Github with each release. Current (though not necessarily stable) files can be accessed on our [GrabCAD partner space](https://workbench.grabcad.com/workbench/projects/gcvN9Xsi01SW-lFGhJRj_-4vqndCMFAaoUt_-UQBdidnVn#/space/gc8b8c582LagITdwrMEId6wysTlJX_nukUvWoRwEQ_1f4U).

To download a zip file with all of the v0.1 Solidworks CAD files including drawings, click [HERE](href="https://docs.google.com/uc?export=download&id=0B2wAunwURQNsNWU1NjcyOGMtYWI0Ni00MzQ5LTg3ZTAtOTc5ZjUwMmZiZDMy").

#### The Thunderhead converts clean and dry PET flake directly into 3D printing Filament
<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Flake_To_Filament.jpg" width="600" align="middle">

# Table of Contents

- [Goals](#goals)
- [Use Case](#use-case)
- [Current Capabilities](#current-capabilities)
- [PET Plastic](#pet-plastic)
- [Safety and Liability](#safety-and-liability)
- [Building the Thunderhead](#building-the-thunderhead)
- [Software](#software)
- [Operation](#operation)
- [Ongoing Work](#ongoing-work)
- [Contributing](#contributing)
- [Maintainers](#maintainers)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Goals
The Thunderhead is designed with the intent of making it possible to recycle plastic from the post consumer waste stream into 3D printing filament on a small scale with minimal start up capital required. This makes the following possible:
- Low cost 3D printing filament anywhere in the world
- Enable local capture of the value contained in waste plastic
- Access to expensive or hard to find items via 3D printing (eg. [Open Flexure Microscope](https://github.com/rwb27/openflexure_microscope))
- Small scale business opportunities without need for large amounts of capital
- Enable local recycling where it is otherwise not possible

## Use Case
Techfortrade's work in Nairobi is an example of what can be done with the Thunderhead Filament Extruder. In 2018, Techfortrade 3D printed 50 digital microscopes that were distributed to 12 local schools. The microscopes were made using filament from extruder. The filament was 100% recycled from locally collected waste plastic. 

<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/Thunderboard-Compatable/img/Nairobi%20Work.jpg" width="800" alt="Nairobi Work">

## Current Capabilities

**Diameter:** The Thunderhead does not yet extrude perfect filament meeting the standard diameter specifications for most 3D printers. The main issue is that the diameter fluctuates during extrusion. Typically the extruder will produce filament in the 1.8 to 1.6 mm diameter range. However, at times the diameter will move out of this zone to anywhere from 1.5 to 2 mm. Currently, we are using diameter sensors on our 3D printers to adjust for the filament inconsistencies on the fly. The results are very good.

**Plastic Type:** 100% post consumer PET bottle flake is the only plastic that has been tested with this extruder.

**Production:**  Usually around 0.75 kg per hour.

**Power Requirements:** 240 or 120 volt versions of the extruder can be built.

## PET Plastic 
The Thunderhead is designed to extrude Polyethylene Terephthalate (PET or PETE) for the following reasons:

-  Prints  very well on printers such as the [Retr3D](https://workbench.grabcad.com/workbench/projects/gca2J0QcDEIaNjuB-nneDSSlMV6iSH-e0MRxe-ucqSTfrz#/space/gcCrMVB7Ebtl0wVu-_DmtbMccudm1ABAHWKdPWWlo-JM9F)
-  Easy to find nearly anywhere on the planet
-  Has good physical properties
-  Reasonably safe to work with, especially compared to post consumer ABS which often has Brominated Flame Retardants (BFR)

PET is easily identified by the following symbol usually located on the bottom on the bottle:

<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/PET_Recycling_Symbol.png" width="100" align="middle">

There are some challenges to working with PET plastic. A few these are described below. Follow the links to get more detailed information on these and other challenges:

* **Crystalization** - PET crystalizes when cooled slowly. To avoid making filament that is brittle like glass, a water bath is used.
* **Low Viscosity** - When PET melts it has a low viscosity and a low melt strength which makes it difficult to pull into a filament with an even diameter. The Thunderhead uses a cooling tube to help increase the viscosity and melt strength before the plastic leaves the extruder. The water bath also helps to 
* **Hygroscopicity** - PET pulls water out of the air and holds on to it. This water can cause problems during extrusion and printing such as air bubbles, foaming and degredation of the plastic.
* **Hydrolysis** - The polymer chains in PET can break down in the presence of water at elevated temperatures. When this happens, the viscosity of the melt is reduced, making it difficult to extrude. To Avoid this problem, the plastic flakes must be thoroughly dried just before extrusion. 


## Safety and Liability

You are responsible for your own safety. This machine is under development. Please see the text in the license regarding **Disclaimer of Warranties and Limitation of Liability**.


## Building the Thunderhead

#### Major Components of the Thunderhead

<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Extruder_Components.jpg" width="800" align="middle">

1. **Control Box** - Contains the power supply, Arduino, and other circuitry needed to operate the extruder. Note: The starve feeder, diameter sensors and spooler have their own control circuitry and communicate with the master Arduino via IIC. **Note:** The control box is being divided into two. One for mains voltage electronics and one for low voltage electronics.
2. **Starve Feeder**- Used to add flakes to the extruder at a constent rate. Subcomponents are:
   1. Hopper - Holds flake ready to be extruded
   2. Vibratory Conveyer - Moves flake to the balance and keeps flake from bridging, and rat holing.
   3. Balance - Weighs out small portions of flake and then delivers them to the extruder at a constant rate. Feedback from the balance controls the vibratory conveyer.
**Note:** The starve feeder is no longer being used. We are in process of moving to a drying hopper.
3. **Auger Motor and Gear Box** - A large NEMA 42 stepper motor and 3:1 gear box with 3D printed gears. The stepper alows for speed control and the gearbox increases the torque on the auger.
4. **Extruder Body** - The extruder body has many components. The main components are:
   1. Feed Throat - Location where the plastic enters the barrel. Made with internal grooves to improve the feeding of the plastic into the barrel.
   2. Auger - A 1/2 in. diameter, 18 in. long wood auger used to convey the plastic through the barrel. NOTE: This is not designed for plastics extrusion and performs significantly worse than a plastic extrusion screw would. It is much less expensive though.
   3. Barrel - 1/2in I.D. DOM metal pipe through which the auger pushes the plastic. It has two heating zones that are heated by 104 watt 1/2 in. fiberglass insulated heating tape.
   4. Breaker plate - A small disk of metal with a number of holes drilled into it at the downstream end of the barrel. It acts to reduce the twist in the plastic that is caused by the screw, reducing what is called "screw beat" and improving the uniformity of the diameter. 
   5. Cooling tube - A brass tube at the end of the barrel that reduces the temperature of the plastic melt in order to increase its viscosity. The bend in the tube helps to aim the filament at the guide roller at the end of the water bath and improve roundness of the filament. It has two heating zones.
   6. Nozzle - determines diameter of melt as it leaves the extruder. Equiped with its own heating zone so that surface quality of the filament can be improved.
5. **Extruder Stand** - Supports the extruder and has a sheet metal enclosure to collect fumes given off by the extruder.
6. **Diameter Sensors** - Non contact laser diameter sensors with their own control electronics. The first is used to determine the diameter of the melt as it leaves the extruder and control the speed of the outfeed rollers in order to maintain a constant diameter. The second is used to monitor the final diameter and ensure that the set point of the first diameter sensor is correct.
7. **Outfeed Rollers** - Used to pull the filament through the water bath. Their speed determines the diameter of the filament. The rollers are controlled by the primary diameter sensor.
8. **Water Bath** - Used to cool the melt quickly. This is important because otherwise, the PET would neck down to a very small diameter or cool too slowly and crystalize. Crystalized plastic is too brittle to work with a 3D printer. **NOTE:** The water bath's design has changed. It is longer and not as deep.
9. **Spooler** - Winds the filament up onto a spool. The spooler is still being worked on, early designs fought with the outfeed rollers and caused uneven filament diameters. 

Before you begin to build the Thunderhead, it would be a good idea to familiarize yourself with the machine and what is required for a successful build. The build documentation for the Thunderhead has been divided into several major components:
* [Extruder Body](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Extruder-Body)
* [Auger Motor and Gear Box](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Auger-Motor-and-Gear-Box)
* [Extruder Stand](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Extruder-Stand)
* [Balance](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Balance)
* [Vibratory Conveyor Stand](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Vibratory-Conveyor-Stand)
* [Vibratory Conveyor](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Vibratory-Conveyor)
* [Water Bath](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Water-Bath)
* [Primary Diameter Sensor](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Primary-Diameter-Sensor)
* [QC Diameter Sensor](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/QC-Diameter-Sensor)
* [Outfeed](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Outfeed)
* [Thunderboard Shield](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Thunderboard-Shield)
* [Low Voltage Electronics](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Low-Voltage-Electronics)
* [Mains Voltage Electronics](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Mains-Voltage-Electronics)
* [Final Assembly and Wiring](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki/Assembly-and-Wiring)

#### Major Tools Needed ####

Note that you don't necessarily have to own all of these tools. A local shop could do some of the work for you. Especially the welding, lathe and milling work. Each component of the extruder has a "Building the Parts" page where tools needed to build each part are listed.

* Drill Press
* Metal Lathe - Threading the barrel and making the shaft for the gear box
* Welding (stick, oxy-acetalene or other) - For welding frames together
* 3D printer - Many of the complex parts in the machine are 3D printed
* Milling Machine (optional) - For milling flats into a few parts. Could be done with grinder and hand files though more time consuming.
* Horizontal band saw (optional) - For cutting stock metal to size. A hacksaw and vice will work, but will be slower.


## Software

Please refer to our [wiki](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki) for detailed information on the use of the various bits of code kept in this repository.

Five firmware installations must be completed to get the Thunderhead up and running. These are:

- **Thunderware.ino** - for the Arduino mega 2560 that controls the machine (located in the controller box)
- **Diameter_Sensor.ino (x2)** - Install on <u>both</u> the primary and QC diameter sensor Arduino Nanos.

Additionally, there is code written in Processing called **Extruder_Data_visualizer.pde** that produces real time graphs of the the output of the diameter sensors as well as the outfeed roller RPM. This can be useful for tuning the PID in the primary diameter sensor that controls the filament diameter.

## Ongoing Work

All the of the most up to date CAD files can be found [here on our GrabCAD Workbench](https://workbench.grabcad.com/workbench/projects/gcvN9Xsi01SW-lFGhJRj_-4vqndCMFAaoUt_-UQBdidnVn#/space/gc8b8c582LagITdwrMEId6wysTlJX_nukUvWoRwEQ_1f4U). The following are a few ideas that we are hoping to pursue:

### Planned Improvements and Experiments ###

#### Feedback Control ####

The non-contact diameter sensors are now working so we can get real time information on diameter. The code for using feedback control to maintain constant diameter is also in place. What needs to be done now is to find the correct  placement of the sensor and tune the PID.

#### Drying hopper ####

Currently the plastic is dried and then put into the hopper where it sits and
absorbs moisture. With a drying hopper, the plastic would be continuously dried
and would have no chance to absorb moisture before entering the machine. This
may help improve the melt viscosity and consistency by reducing the amount of polymer
hydrolysis.

The drying hopper has been designed, built and tested on its own. So far, it looks very promising. What remains is to test the drying hopper with the extruder. Before that can happen, we've got to get it from Seattle to Nairobi. 

#### New Filament Support/Guiding Strategy ####
The shape and diameter of the filament is essentially set when the hot plastic
enters the water bath. Unwanted movement of the filament down stream from this
point can greatly impact the shape of the filament. New strategies for guiding
the filament in a controlled manner need to be explored. We have recently redesigned the water bath. It is now longer and has a 10 foot long piece of aluminum angle positioned like a "V" under the water that helps to gently constrain the movement of the filament. It has also been noted that movement of the filament down stream of the outfeed rollers (especially twisting) impacts the movement of the filament at the nozzle.

#### Nozzle Geometry and Drawdown ####
It may be fruitful to explore different nozzle geometries and the amount and
rate of drawdown. What are the optimal conditions for consistent filament?

#### Test Different Sources of PET ####
Not all PET resins are the same. By testing resins from various bottle sources
and even virgin pellets, it may be possible to determine whether or not some
sources have more desirable characteristics than others.

#### Melt Filter ####
A screen should be added just up stream of the breaker plate. This screen will
catch debris and improve the quality of the filament. A down side is that a melt filter may reduce, perhaps greatly, the output of the machine.

#### Explore potential additives
Desiccating agents such as CaO (quicklime) or even Portland cement might
possibly be added to scavenge water remaining in the melt, which would help
improve viscosity. Nucleating agents such as sodium benzoate and talc might be
used to encourage crystal growth, growing more numerous and smaller crystals
which may help to reduce the brittleness of crystalline polymer. Could this be a route to producing printable crystalline PET?


## Contributing

We'd love your help! You can contribute in many ways. Here are a few:

* Technical support on designs, code etc.
* Help improve the wiki and other documentation.
* Testing. Different Extrusion parameters, code, etc.
* Connect us with other interested individuals and groups.
* Donate! [Techfortrade](http://www.techfortrade.org/) is a non profit organization working to create business opportunities in low resource settings.
<a href="https://www.globalgiving.org/projects/digital-blacksmiths-3d-printing-from-trash/"><img src="https://www.globalgiving.org/img/buttons/donate_now.png" alt="Donate Now"/></a>


## Maintainers

[Matthew Rogge](https://github.com/Maaphoo) is currently the maintainer of this repository.

## Acknowledgements

The following people and organizations provided valuable help and guidance over
the course of the project:

**Matt Clark** who provided hundreds of free man hours to assist with the re-design process.

[Michael Uttmark](https://github.com/biosafetylvl5) who worked as an intern for Techfortrade. He did a huge amount of work on the code, electronics and documentation.

**Frank Schoofs** who volunteered his material science expertise to assist with thermal modeling required to design heating and cooling sections of the extruder.

**Vasileios Grammatikakis** an electronics expert who has assisted with improvements to the Thunderhead electronics.

**Unilever plc.** whose PET specialists have provided insights into working with PET, drying, and testing.

## 

## License

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a>
This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

