This wiki provides instructions for building the ADA Mouth. For each section, we recommend reading through each of the section's steps before attempting it.

Check out the videos [here](https://www.youtube.com/watch?v=ZxVxqeChxVc) and [here](https://www.youtube.com/watch?v=1Y0yb5UmyZ8) to see the final result.

___
## Prerequisites

In this section, we will provide resources for obtaining the parts necessary to build the ADA Mouth.

**Bill of Materials**

The bill of materials describes the necessary materials for building the ADA Mouth, including links to vendors. It can be downloaded [here](https://github.com/personalrobotics/ada_mouth/raw/master/docs/mouth_bom.xlsx).

**3D Printed Parts**

All of the parts that must be printed are provided as .stl files [here](https://github.com/personalrobotics/ada_mouth/tree/master/mouth_hw/STL). Each file should be printed once. 

**Tools**

The following tools will be used/helpful for building the ADA mouth:
1. Soldering Iron
2. Tweezers
3. Wire Cutter / Stripper
4. Phillips / Flat Head Screw Driver
5. Allen Keys (for M5 Screw)
6. Scissors
7. Exacto Knife
8. Sharpie / Marker
9. Hot Glue Gun (optional)

___
## Mouth Assembly

In this section we will assemble the mouth. This includes preparing the mouth for actuation and sensorization. 

1. Remove the two screws that attach the angular metallic plate to the bottom of the lower mandible of the typodont.

2. Replace the metallic plate with the 3D printed plate (_mouth_joint.stl_) and use the original screws to mount it in place.    
[[/images/bottom_mandible_joint.png|width=300px]]    
_The 3D printed plate is attached to the bottom mandible._

3. Make a horizontal slit of approximately 1 inch length in the center of the back of both mouth covers. This slit will eventually be used to allow sensor wires to pass into the mouth (more details in later steps).    
[[/images/cover_wire_slit.png|width=300px]]    
_A horizontal slit will later allow wires to pass through the mouth._

4. Place a roughly 3/4" by 1" patch of velcro on both the floor and roof of the inner mouth.    
[[/images/cavity_velcro.png|width=300px]]    
_A patch of velcro placed on the floor of the mouth._

5. Unscrew the upper and lower mandibles of the typodont from the hinge joint. Place the mandibles inside one of the mouth covers. Then place the unused mouth cover over the used one so that the mandibles are now covered by two mouth covers. Re-attach the now covered mandibles to the hinge joint. Make sure that the upper mandible is above the lower mandible when re-attaching. If the original screws are not long enough, use the longer screws that came with the typodont. If it is difficult to line up the screw holes of the hinge, covers, and typodont mandibles, one can thread a rigid piece of wire through a set of holes that need to be lined up. Once the holes are lined up, hold everything in place, remove the wire, and put in the screw. After inserting the screws, adjust the mouth covers as necessary to best cover the typodont.    
[[/images/mouth_covers.png|width=300px]]    
_Both mouth covers have been placed over the typodont. Ignore the dark spot in the cheek for now._

6. Cut a slit in the bottom mandible mouth covering so that the 3D printed plate (_mouth_joint.stl_) can protrude out of the covering. The slit should be large enough such that the printed plate's circular ring fully protrudes out from the covering.    
[[/images/mandible_joint_slit.png|width=300px]]    
_Slits in the bottom of the mouth coverings allow the printed plate to protrude out._ 

___
## Circuitry Mount Assembly

In this section we will mount the servo motor, sensing circuitry, and processor.

1. Orient the servo motor  (do not attach the servo arm yet) so that its wires are close to the **square** hole in the circuitry mount (_mouth_circuitry_mount.stl_). Thread the motor's wires through this hole and then place the servo motor inside of the circuitry mount. 

2. Slip four M3 hex nuts into the inlets below the servo motor's mounting holes. Use four M3 screws to mount the motor in place.

3. Orient the mounted motor towards yourself such that you are facing the motor's pinion gear. From this perspective, note the direction in which the servo wires protrude from the mount. Mount the servo arm onto the pinion perpendicular to this direction such that the arm protrudes away from the mount.  Use the screw provided with the servo motor to secure the arm to the motor.    
[[/images/servo_arm.png|width=300px]]    
_The servo motor is mounted._

4. Orient the Arduino Uno such that its USB port is close to the servo motor wires. Slip M2 hex nuts into the inlets near its mounting holes, and use four 14mm M2 screws to mount it in place.    
[[/images/arduino_mounted.png|width=300px]]    
_The Arduino Uno is mounted. Ignore the wires coming out of the Arduino for now._

5. Use a soldering iron to gently push an M2 screw insert into each of the 16 holes on the back of the circuitry mount.

6. Place four 10mm M2 screws through one of the strain gauge PCB's mounting holes, and slip two M2 hex nuts onto each screw. The bottom of the bottom hex nut should be approximately 6mm away from the end of the screw. 

7. Orient the strain gauge PCB such that its right angle male headers are close to the Arduino. Align the board with a set of screw inserts (which were inserted in step 5), and then twist in the screws to secure the board to the circuitry mount.

8. Repeat the previous two steps for the three remaining strain gauge PCBs.    
[[/images/strain_gauge_mounted.png|width=300px]]    
_The four strain gauges are mounted. Ignore the wires coming out of the boards for now._ 

___
## Power and Signal Wiring

In this section we will build a connector for power input to the motor and connect the strain gauge PCBs and motor to the Arudino Uno.

1. Take two (preferably black or brown) male-to-female jumper cables and cut off each of the female ends. Splice both of these jumper wires to the exposed black wire of the _female to wire lead barrel connector_. If the barrel connector's exposed wires are pre-tinned, it can be useful to cut the pre-tinned portion off before splicing. Use 1/8" heatshrink. If you are unfamiliar with the process of wire splicing, watch this [video](https://youtu.be/r7GlDBge_WU?t=321).

2. Take a (preferably red) male-to-female jumper cable and cut off the female end. Splice this jumper cable to the exposed red wire of the barrel connector. Use 1/8" heatshrink.    
[[/images/barell_connector.png|width=300px]]    
_The spliced barrel connector._

3. Using the spliced male ends, connect the black wire of the barrel connector to the brown wire of the servo AND to one of the GND pins of the Arduino UNO. Connect the red wire of the barrel connector to the red wire of the servo. Use a (preferably orange) male-to-male jumper cable to connect the orange wire of the servo to **Pin 9** on the Arduino Uno. 

4. Take four (preferably red) male-to-female jumper cables and cut each one in half. Splice four of the female ends to one of the male ends. Use 1/8" heatshrink. Note that this spliced-together cable will go from the right angle male header of each of the strain gauge boards to the 5V pin on the Arduino. So you can further trim the ends of the wires prior to splicing in order to ease cable management.

5. Take four (preferably black or brown) male-to-female jumper cables and cut each one in half. Splice four of the female ends to one of the male ends. Use 1/8" heatshrink. Note that this spliced-together cable will go from the right angle male header of each of the strain gauge boards to the GND pin on the Arduino. So you can further trim the ends of the wires prior to splicing in order to ease cable management.

6. Note the right angle male header and the large, mostly-silver capacitor (it might say something like 'CK 220 10V' on top) on the strain gauge board. We are interested in the male header pin that is the closest to this capacitor (alternatively, the pins are labelled below the board and we are interested in the one that is labeled 'GND'). For each strain gauge board, connect this pin to one of the female ends of the (preferably black or brown) cable created in step 5. Connect the male end of this cable to one of the GND pins of the Arduino Uno.    
[[/images/strain_gauge_wires.png|width=300px]]     
_Black wires go to GND. Red wires go to VCC. Blue wires connect to the boards' outputs._

6. Here we are interested in the middle pin of the strain gauges' right angle male header (also labeled 'VCC' on the bottom of the board). For each strain gauge board, connect this pin to one of the female ends of the (preferably red) cable created in step 4. Connect the male end of this cable to the 5V pin of the Arduino Uno.

7. Here we are interested in the pin of the strain gauges' right angle male header that is farthest away from the capacitor mentioned in step 6 (also labeled 'Out' on the bottom of the board). For the strain gauge board closest to the Arduino Uno's USB port, use a male-to-female jumper cable to connect this pin to the Arduino Uno's **A0** pin. For the strain gauge board 2nd closest to the Arduino Uno's USB port, use a male-to-female jumper cable to connect this pin to the Arduino Uno's **A1** pin. Then 3rd closest's pin should be connected to **A2**, and 4th closest's pin should be connected to **A3**.    
[[/images/arduino_wiring.png|width=480px]]    
_Blue wires go to A0-A3. Black wires from the strain gauge boards and servo go to GND. Red wire from the strain gauges goes to 5V. Orange wire from the servo goes to pin 9._ 

8. After double checking that all of the wires are going to the correct pins, you can (optionally) use hot glue to reinforce any of the jumper wire connections. 
___
## Mouth Actuation

In this section we will couple the lower mandible of the typodont to the servo motor.

1. Attach the typodont mounting pole to the edge of a table or other rigid surface using the clamp at the base. Orient the pole so that it points towards the ceiling. 

2. Orient the circuitry mount so that the servo motor arm is closer to the ground. Slip the circuitry mount onto the typodont mounting pole.    
[[/images/circuitry_mount_pole.png|width=300px]]    
_The circuitry mount has been slipped onto the pole._ 

3. Slip a M3 hex nut into the inlet near the top of the circuitry mount's pole hole. Insert an M3 screw to secure the circuitry mount to the pole. **The top of the circuitry mount's pole hole should be approximately 11.15cm from the top of the pole.**

4. Slip a M3 hex nut into the inlet near the bottom of the circuitry mount's pole hole. Insert an M3 screw to further secure the circuitry mount to the pole.    
[[/images/pole_mounted.png|width=300px]]    
_Screws pressing against the pole secure the circuitry mount in place._ 

5. Slip the typodont onto the typodont mounting pole. Orient the typodont so that its mounting screw is aligned with the screws that mount the circuitry mount to the pole. Twist the typodont's mounting screw so that the typodont is secured in place. **The top of the typodont's pole mounting hole should be approximately 7mm from the top of the pole.**    
[[/images/typodont_mounted_pole.png|width=300px]]    
_The typodont is mounted on the pole._

6. Optionally, use a sharpie/marker to mark the pole at the points where it comes out of the top and bottom of the circuitry mount's pole hole, and at the points where it comes out of the top and bottom of the typodont's pole mount hole. This is useful in case you ever have to remount the circuitry mount and/or typodont.

7. Insert an M3 hex nut into the hex shaped inset of the 3D printed link (_mouth_servo_link.stl_). Orient the link so that the inserted hex nut is pressed against the most distal mounting hole of the servo arm. Insert a M3 screw on the side of the link opposite of the hex nut in order to secure the link to the servo arm.    
[[/images/servo_extension.png|width=300px]]    
_The 3D printed link is mounted to the end of the servo arm._  

8. Connect the other end of the 3D printed link with the 3D printed plate protruding out of the bottom of the bottom typodont mandible by lining up their holes and pushing a dowel pin through.    
[[/images/passive_joint.png|width=300px]]    
_The lower mandible is now coupled to the servo through a passive joint._  
___
## Mouth Sensorization

In this section we will mount strain gauges to the top, bottom, and sides of the mouth cavity.

1. De-solder the strain gauge wires from each of the strain gauge boards. Do NOT attempt to remove the wires from the strain gauge itself, as this will most likely cause the strain gauge to melt. Note that when we eventually re-solder these wires to the strain gauge board, it won't matter which wire went into which hole because strain gauges do not have polarity (although each hole should have exactly one wire in it).

2. For each strain gauge, splice each strain gauge wire to a 30cm long piece of 30 gauge stranded electrical wire. Use 1/16" heatshrink.

3. Carefully remove the foam from four of the foam brushes.

4. Carefully insert each strain gauge into a piece of foam through the existing opening.    
[[/images/strain_gauge_foam.png|width=300px]]    
_The strain gauge is inserted into the foam._

5. For each piece of foam, put a sandwich of two pieces of velcro on the outer surface such that one piece of velcro's adhesive is attached to the foam and the other's adhesive faces outwards unattached. Take two of these foams and place each one inside of a tiny bag such that the unused adhesive side attaches to the inside of the bag. These two pieces of foam will serve as the top and bottom sensors of the mouth. The other two will serve as the side sensors of the mouth. Remove any labels or stickers from the tiny bags and then place another piece of velcro on the outer surface such that they are compatible with the velcro already on the top and bottom of the mouth cavity. Seal the zip-lock on the bags as much as possible.    
[[/images/strain_gauge_bag.png|width=300px]]    
_A zipped bag covers the foam-encased strain gauge._  

6. For each pair of strain gauge wires, loosely twist their ends together. This will help us later identify which wires form a pair before re-soldering them into the strain gauge boards.

7. Feed the strain gauge wires for the top and bottom strain gauge sensors through the back of the mouth covering back towards the strain gauge boards. Gently pull the wire through until the bagged foam is in place at the top/bottom of the mouth cavity. Press them against the pieces of velcro inside of the mouth cavity to secure them in place.    
[[/images/top_bottom_strain_gauge.png|width=300px]]    
_The two bagged strain gauges have been secured to the top and bottom of the mouth cavity._

8. Fold approximately 1cm of the outer mouth covering back over itself. Feed the strain gauge wires for the side strain gauge sensors along the left and right sides of the mouth **between** the two mouth covers and out the back of the mouth covering. Orient the foam such that the unused velcro adhesive will press against the inside of the **outer mouth covering**. Gently pull the strain gauge wires through until the foam is positioned such that it will not protrude out of the mouth covering when it is in its usual position. Once the velcro has been adhered (i.e. the side sensors are mounted), unfold the outer covering back to its usual position.    
[[/images/side_strain_gauge.png|width=300px]]    
_With the outer covering partially rolled back, the side strain gauges are inserted._  

9. For each pair of strain gauge wires, untwist them and trim off any excess wire before re-soldering them into a pair of holes on one of the strain gauge boards. Note that strain gauges are essentially resistors so they do not have a polarity. 
* The left mouth sensor wires should go in the 2nd lowest strain gauge board.
* The right mouth sensor wires should go in the lowest strain gauge board.
* The top mouth sensor wires should go in the highest strain gauge board.
* The bottom mouth sensor wires should go in the 2nd highest strain gauge board.    
[[/images/resolder_stain_gauge.png|width=300px]]    
_Strain gauge wires come out of the back of the mouth coverings and into the strain gauge boards._
___
## Software Setup

In this section we will setup the Arduino programming environment and install _ada_mouth_ ROS package.

1. If not already installed, [install ROS](http://wiki.ros.org/ROS/Installation) onto your laptop/desktop.

2. [Setup a ROS workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment), and clone the _ada_mouth_ repo into its _src_ directory:    
`git clone https://github.com/personalrobotics/ada_mouth`

3. Navigate to the root directory of your ROS workspace and compile using `catkin_make`.

4. If your computer is not already setup to program the Arduino Uno, follow this [guide](https://www.arduino.cc/en/Guide/ArduinoUno).

5. Upload the [_fw/mouth_ctrl.ino_](https://github.com/personalrobotics/ada_mouth/blob/master/fw/mouth_ctrl.ino) firmware to the Arduino Uno. 

___
## Mouth Testing
In this section we will test the strain gauge sensors and command the mouth to move.

1. Optionally, we can first mount the **ADA Mouth** to the wheelchair. First mount the 3D printed base (_mouth_base_mount.stl_) to the adjustable attachment located near the headrest of the wheelchair using two M5 hex nuts and two M5 screws. Then detach the mouth's mounting pole clamp from the table and re-clamp it to the 3D printed base. Adjust the joints of the wheelchair's adjustable attachment and the mounting pole to orient the mouth as desired.    
[[/images/base_mount.png|width=300px]]      
_The 3D printed base mount connected to the wheelchair attachment._

2. Plug the 12V power adapter into wall power. Then plug the other end into the female barrel connector to provide power to the servo motor.

3. Source the workspace that contains the _ada_mouth_ ROS package. Then run the mouth driver script:    
`rosrun ada_mouth mouth_serial.py`

4. In a separate terminal, use the following command to view the sensor gauge values:    
`rostopic echo /mouth_contact`

5. The sensor gauge values should change if you press on the pieces of foam that encase the sensors. Also, you can adjust the baseline values of the strain gauges by twisting the blue potentiometer on the strain gauge boards with a flat head screw driver if desired.

6. The _mouth_client.py_ script sends a position command to the mouth. It can be run using the following terminal command:    
`rosrun ada_mouth mouth_client.py`    
You can adjust the command that is sent to the mouth by changing the _CMD_TARGET_ variable near the top of the script.    
[[/images/mouth_mounted.png|width=480px]]    
_The mouth mounted to the wheelchair._  