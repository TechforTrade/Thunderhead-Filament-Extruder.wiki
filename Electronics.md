The 12V electronics have been separated from the high voltage electronics to reduce noise in the system. The Thunderhead is controlled by an Arduino Mega. You will need to build (or have built for you) the Thunderboard shield that provides the link between the Arduino and the rest of the machine. Instructions for building the Thunderboard can be found on the Thunderboard Shield page.
***
## Bill of Materials
<table>
  <tr>
    <th>Image</th>
    <th>Name</th>
    <th>Description</th>
    <th>Source</th>
    <th>Qty</th>
  </tr>

  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Arduino Mega.jpg" width="100" alt="Arduino Mega"></td>
    <td>Arduino Mega</td>
    <td>2560 Rev 3</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Thunderboard Shield.jpg" width="100" alt="Thunderboard Shield.jpg"></td>
    <td>Thunderboard Shield</td>
    <td><a href="www.link.here">Documentation Page</a></td>
    <td>Made</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/Solid State Relay.jpg" width="100" alt="Solid State Relay.jpg"></td>
    <td>Solid State Relay</td>
    <td>32 VDC Control, 10A 24 - 280 VAC-OUT(Zero-crossing).</td>
    <td> <a href="http://goldelectric.ca/index.php?route=product/product&product_id=1436">Gold Electric-Tech SAP2410D</a> or similar</td>
    <td>2</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/12V Power Supply.jpg" width="100" alt="12V Power Supply.jpg"></td>
    <td>12V Power Supply</td>
    <td>20A capaity or more (18A in a pinch). Server power supplies work great</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/DM2722A.jpg" width="100" alt="Stepper Driver.jpg"></td>
    <td>Stepper Driver</td>
    <td>Model number DM2722A. Buy with Stepper motor</td>
    <td>from Longs Motor via <a href="https://www.ebay.com/itm/Nema42-Stepper-Motor-4120oz-in-42HS6480-201mm-DM2722A-110-230V-4leads-CNC-Mill/151331993403?hash=item233c16f73b:g:9xYAAOSwdB5bbURf:rk:1:pf:0">Ebay</a></td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/img/DM2722A.jpg" width="100" alt="Stepper Driver.jpg"></td>
    <td>Stepper Driver</td>
    <td>Model number DM2722A. Buy with Stepper motor</td>
    <td>from Longs Motor via <a href="https://www.ebay.com/itm/Nema42-Stepper-Motor-4120oz-in-42HS6480-201mm-DM2722A-110-230V-4leads-CNC-Mill/151331993403?hash=item233c16f73b:g:9xYAAOSwdB5bbURf:rk:1:pf:0">Ebay</a></td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/Power Switch.jpg" width="100" alt="Stepper Driver.jpg"></td>
    <td>Power Switch</td>
    <td>10A Rocker Switch 250V AC</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/In Line GFCI.jpg" width="100" alt="In Line GFCI.jpg"></td>
    <td>In Line GFCI</td>
    <td>Make sure it meets your voltage requirements (120 or 240v)</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/Inlet Male Power Socket with Fuse Rocker Switch.jpg" width="100" alt="Inlet Male Power Socket with Fuse Rocker Switch.jpg"></td>
    <td>Inlet Male Power Socket with Fuse Rocker Switch</td>
    <td>Make sure it meets your voltage requirements (120 or 240v)</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Thunderhead-Filament-Extruder/blob/master/Inlet Male Power Socket with Fuse Rocker Switch.jpg" width="100" alt="Inlet Male Power Socket with Fuse Rocker Switch.jpg"></td>
    <td>Inlet Male Power Socket with Fuse Rocker Switch</td>
    <td>Make sure it meets your voltage requirements (120 or 240v)</td>
    <td>Various</td>
    <td>1</td>
  </tr>
</table>

***
## Photo Attributions
Arduino Mega by David Mellis at [Flickr](https://www.flickr.com/photos/mellis/4784333051)

DM2722A by Longs Motor at (http://www.longs-motor.com/stepper-motor-driver-dm2722a.html)