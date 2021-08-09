This wiki provides instructions for building the ADA Mouth. For each section, we recommend reading through each of the section's steps before attempting it.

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

3. Make a horizontal slit of approximately 1 inch length in the center of the back of both mouth covers. This slit will eventually be used to allow sensor wires to pass into the mouth (more details in later steps).

4. Place a roughly 3/4" by 1" patch of velcro on both the floor and roof of the inner mouth.

5. Unscrew the upper and lower mandibles of the typodont from the hinge joint. Place the mandibles inside one of the mouth covers. Then place the unused mouth cover over the used one so that the mandibles are now covered by two mouth covers. Re-attach the now covered mandibles to the hinge joint. Make sure that the upper mandible is above the lower mandible when re-attaching. If the original screws are not long enough, use the longer screws that came with the typodont. If it is difficult to line up the screw holes of the hinge, covers, and typodont manibles, one can thread a rigid piece of wire through a set of holes that need to be lined up. Once the holes are lined up, hold everything in place, remove the wire, and put in the screw. After inserting the screws, adjust the mouth covers as necessary to best cover the typodont.

6. Cut a slit in the bottom mandible mouth covering so that the 3D printed plate (_mouth_joint.stl_) can protrude out of the covering. The slit should be large enough such that the printed plate's circular ring fully protrudes out from the covering.

___
## Circuitry Mount Assembly

In this section we will mount the servo motor, sensing circuitry, and processor.

1. Orient the servo motor  (do not attach the servo arm yet) so that its wires are close to the **square** hole in the circuitry mount (_mouth_circuitry_mount.stl_). Thread the motor's wires through this hole and then place the servo motor inside of the circuitry mount. 

2. Slip four M3 hex nuts into the inlets below the servo motor's mounting holes. Use four M3 screws to mount the motor in place.

3. Orient the mounted motor towards yourself such that you are facing the motor's pinion gear. From this perspective, note the direction in which the servo wires protrude from the mount. Mount the servo arm onto the pinion perpendicular to this direction such that the arm protrudes away from the mount.  Use the screw provided with the servo motor to secure the arm to the motor.

4. Orient the Arduino Uno such that its USB port is close to the servo motor wires. Slip M2 hex nuts into the inlets near its mounting holes, and use four 14mm M2 screws to mount it in place.

5. Use a soldering iron to gently push an M2 screw insert into each of the 16 holes on the back of the circuitry mount.

6. Place four 10mm M2 screws through one of the strain gauge PCB's mounting holes, and slip two M2 hex nuts onto each screw. The bottom of the bottom hex nut should be approximately 6mm away from the end of the screw. 

7. Orient the strain gauge PCB such that its right angle male headers are close to the Arduino. Align the board with a set of screw inserts (which were inserted in step 5), and then twist in the screws to secure the board to the circuitry mount.

8. Repeat the previous two steps for the three remaining strain gauge PCBs.

___
## Power and Signal Wiring

In this section we will build a connector for power input to the motor and connect the strain gauge PCBs and motor to the Arudino Uno.

1. Take two (preferably black or brown) male-to-female jumper cables and cut off each of the female ends. Splice both of these jumper wires to the exposed black wire of the _female_to_wire_lead_barrel_connector_. If the barrel connector's exposed wires are pre-tinned, it can be useful to cut the pre-tinned portion off before splicing. Use 1/8" heatshrink. If you are unfamiliar with the process of wire splicing, watch this [video](https://youtu.be/r7GlDBge_WU?t=321).

2. Take a (preferably red) male-to-female jumper cable and cut off the female end. Splice this jumper cable to the exposed red wire of the barrel connector. Use 1/8" heatshrink.

3. Using the spliced male ends, connect the black wire of the barrel connector to the brown wire of the servo AND to one of the GND pins of the Arduino UNO. Connect the red wire of barrel connector to the red wire of the servo. Use a (preferably orange) male-to-male jumper cable to connect the orange wire of the servo to **Pin 9** on the Arduino Uno. 

4. Take four (preferably red) male-to-female jumper cables and cut each one in half. Splice four of the female ends to one of the male ends. Use 1/16" heatshrink. Note that this spliced-together cable will go from the right angle male header of each of the strain gauge boards to the 5V pin on the Arduino. So you can further trim the ends of the wires prior to splicing in order ease cable management.

5. Take four (preferably black or brown) male-to-female jumper cables and cut each one in half. Splice four of the female ends to one of the male ends. Use 1/16" heatshrink. Note that this spliced-together cable will go from the right angle male header of each of the strain gauge boards to the GND pin on the Arduino. So you can further trim the ends of the wires prior to splicing in order ease cable management.

6. Note the right angle male header and the large, mostly-silver capacitor (it might say something like 'CK 220 10V' on top) on the strain gauge board. We are interested in the male header pin that is the closest to this capacitor (alternatively, the pins are labelled below the board and we are interested in the one that is labeled 'GND'). For each strain gauge board, connect this pin to one of the female ends of the (preferably black or brown) cable created in step 5. Connect the male end of this cable to one of the GND pins of the Arduino Uno.

6. Here we are interested in the middle pin of the strain gauges' right angle male header (also labeled 'VCC' on the bottom of the board). For each strain gauge board, connect this pin to one of the female ends of the (preferably red) cable create in step 4. Connect the male end of this cable to the 5V pin of the Arduino Uno.

7. Here we are interested in the pin of the strain gauges' right angle male header that is farthest away from the capacitor mentioned in step 6 (also labeled 'Out' on the bottom of the board). For the strain gauge board closest to the Arduino Uno's USB port, use a male-to-female jumper cable to connect this pin to the Arduino Uno's **A0** pin. For the stain gauge board 2nd closest to the Arduino Uno's USB port, use a male-to-female jumper cable to connect this pin to the Arduino Uno's **A1** pin. Then 3rd closest's pin should be connected to **A2**, and 4th closest's pin should be connected to **A3**.

8. After double checking that all of the wires are going to the correct pins, you can (optionally) use hot glue to reinforce any of the jumper wire connections. 
___
## Mouth Actuation

In this section we will couple the lower mandible of the typodont to the servo motor.

1. Attach the typodont mounting pole to the edge of a table or other rigid surface using the clamp at the base. Orient the pole so that it points towards the ceiling. 

2. Orient the circuitry mount so that the motor is closer to the ground. Slip the circuitry mount onto the typodont mounting pole.

3. Slip a M3 hex nut into the inlet near the top of the circuitry mount's pole hole. Insert an M3 screw to secure the circuitry mount to the pole. **The top of the circuitry mount's pole hole should be approximately 11.15cm from the top of the pole.**

4. Slip a M3 hex nut into the inlet near the bottom of the circuitry mount's pole hole. Insert an M3 screw to further secure the circuitry mount to the pole.

5. Slip the typodont onto the typodont mounting pole. Orient the typodont so that its mounting screw is aligned with the screws the mount the circuitry mount to the pole. Twist the typodont's mounting screw so that the typodont is secured in place. The top of the typodont's pole mounting hole should be approximately 7mm from the top of the pole.

6. Optionally, use a sharpie/marker to mark the pole at the points where it comes out of the top and bottom of the circuitry mount's pole hole, and at the points where it comes out of the top and bottom of the typodont's pole mount hole. This is useful in case you ever have to remount the circuitry mount and/or typodont.

7. Insert an M3 hex nut into the hex shaped inset of the 3D printed link (_mouth_servo_link_). Orient the link so that the inserted hex nut is pressed against the most distal mounting hole of the servo arm. Insert a M3 screw on the side of the link opposite of the hex nut in order to secure the link to the servo arm.

8. Connect the other end of the 3D printed link with the 3D printed plate protruding out of the bottom of the bottom typodont mandible by lining up their holes and pushing a dowel pin through.