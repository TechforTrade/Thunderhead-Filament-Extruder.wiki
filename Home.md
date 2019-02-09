<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/Thunderboard-Compatable/img/Thunderhead_Render-1.jpg" width="800" alt="Nairobi Work">

# Thunderhead Filament Extruder

The Thunderhead filament extruder is an open source, small scale extruder designed by Techfortrade that can be used for recycling PET plastic bottle flake directly into 3D printing filament. A special emphasis throughout the design has been placed on using affordable and easily attainable materials. This repository serves as a host for the documentation and code used with the machine. We are using GrabCAD Workbench for the hardware development and will place links to the CAD files here on Github with each release. Current (though not necessarily stable) files can be accessed on our [GrabCAD partner space](https://workbench.grabcad.com/workbench/projects/gcvN9Xsi01SW-lFGhJRj_-4vqndCMFAaoUt_-UQBdidnVn#/space/gc8b8c582LagITdwrMEId6wysTlJX_nukUvWoRwEQ_1f4U).


# Table of Contents

- [PET Plastic](#pet-plastic)
- [Safety and Liability](#safety-and-liability)
- [Building the Thunderhead](#building-the-thunderhead)
- [Software](#software)
- [Operation](#operation)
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





#### The Thunderhead converts clean and dry PET flake directly into 3D printing Filament
<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Flake_To_Filament.jpg" width="600" align="middle">

#### Use in Kenya
Techfortrade's work in Nairobi is an example of what can be done with the Thunderhead Filament Extruder. In 2018, Techfortrade 3D printed 50 digital microscopes that were distributed to 12 local schools. The microscopes were made using filament from extruder. The filament was 100% recycled from locally collected waste plastic. 

<img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/Thunderboard-Compatable/img/Nairobi%20Work.jpg" width="800" alt="Nairobi Work">

Here you will find all of the documentation needed to build and operate the Thunderhead filament extruder.

## Building the Thunderhead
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

## Current Capabilities

**Diameter:** The Thunderhead does not yet extrude perfect filament meeting the standard diameter specifications for most 3D printers. The main issue is that the diameter fluctuates during extrusion. Typically the extruder will produce filament in the 1.8 to 1.6 mm diameter range. However, at times the diameter will move out of this zone to anywhere from 1.5 to 2 mm. Currently, we are using diameter sensors on our 3D printers to adjust for the filament inconsistencies on the fly. The results are very good.

**Plastic Type:** 100% post consumer PET bottle flake is the only plastic that has been tested with this extruder.

**Production:**  Usually around 0.75 kg per hour.

**Power Requirements:** 240 or 120 volt versions of the extruder can be built.



## PET Plastic 
The Thunderhead is designed to extrude Polyethylene Terephthalate (PET or PETE) for the following reasons:

-  Prints  very well on printers such as the Retr3D
-  Easy to find nearly anywhere on the planet
-  Has good physical properties
-  Reasonably safe to work with, especially compared to ABS which often has Brominated Flame Retardants (BFR)

PET is easily identified by the following symbol usually located on the bottom on the bottle:

<img src="./img/PET_Recycling_Symbol.png" width="100" align="middle">



There are some challenges to working with PET plastic. A few these are described below. Follow the links to get more detailed information on these and other challenges:

* **Crystalization** - PET crystalizes when cooled slowly. To avoid making filament that is brittle like glass, a water bath is used.
* **Low Viscosity** - When PET melts it has a low viscosity and a low melt strength which makes it difficult to pull into a filament with an even diameter. The Thunderhead uses a cooling tube to help increase the viscosity and melt strength before the plastic leaves the extruder. The water bath also helps to 
* **Hygroscopicity** - PET pulls water out of the air and holds on to it. This water can cause problems during extrusion and printing such as air bubbles, foaming and degredation of the plastic.
* **Hydrolysis** - The polymer chains in PET can break down in the presence of water at elevated temperatures. When this happens, the viscosity of the melt is reduced, making it difficult to extrude. To Avoid this problem, the plastic flakes must be thoroughly dried just before extrusion. 



## Safety and Liability

You are responsible for your own safety. This machine is under development. Please see the text in the license regarding **Disclaimer of Warranties and Limitation of Liability**.



## Building the Thunderhead

Please refer to our [wiki](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki) for detailed information on building the Thunderhead. 

#### Major Tools Needed ####

Note that you don't necessarily have to own all of these tools. A local shop could do some of the work for you. Especially the welding, lathe and milling work. See the Wiki for a more exhaustive list.

* Drill Press
* Metal Lathe - Threading the barrel and making the shaft for the gear box
* Welding (stick, oxy-acetalene or other) - For welding frames together
* 3D printer - Many of the complex parts in the machine are 3D printed
* Milling Machine (optional) - For milling flats into a few parts. Could be done with grinder and hand files though more time consuming.
* Horizontal band saw (optional) - For cutting stock metal to size. A hacksaw and vice will work, but will be slower.


#### Major Components of the Thunderhead

<img src="./img/Extruder_Components.jpg" width="800" align="middle">

1. **Control Box** - Contains the power supply, Arduino, and other circuitry needed to operate the extruder. Note: The starve feeder, diameter sensors and spooler have their own control circuitry and communicate with the master Arduino via IIC.
2. **Starve Feeder**- Used to add flakes to the extruder at a constent rate. Subcomponents are:
   1. Hopper - Holdes flake ready to be extruded
   2. Vibratory Conveyer - Moves flake to the balance and keeps flake from bridging, and rat holing.
   3. Balance - Weighs out small portions of flake and then delivers them to the extruder at a constant rate. Feedback from the balance controls the vibratory conveyer.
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
8. **Water Bath** - Used to cool the melt quickly. This is important because otherwise, the PET would neck down to a very small diameter or cool too slowly and crystalize. Crystalized plastic is too brittle to work with a 3D printer.
9. **Spooler** - Winds the filament up onto a spool. The spooler is still being worked on, early designs fought with the outfeed rollers and caused uneven filament diameters.


## Software

Please refer to our [wiki](https://github.com/TechforTrade/Thunderhead-Filament-Extruder/wiki) for detailed information on the use of the various bits of code kept in this repository.

Five firmware installations must be completed to get the Thunderhead up and running. These are:

- **Thunderware.ino** - for the Arduino mega 2560 that controls the machine (located in the controller box)
- **StarveFeeder.ino** - Upload to the Arduino Nano that controls the starve feeder.
- **Diameter_Sensor.ino (x2)** - Install on <u>both</u> the primary and QC diameter sensor Arduino Nanos.
- **Spooler.ino** - Upload to the Arduino Nano that controls the spooler.

Additionally, there is code written in Processing called **Extruder_Data_visualizer.pde** that produces real time graphs of the the output of the diameter sensors as well as the outfeed roller RPM. This can be useful for tuning the PID in the primary diameter sensor that controls the filament diameter.

