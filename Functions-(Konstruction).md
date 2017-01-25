# Konstruction

The Konstruction mod adds several pieces that facilitate moving the larger MKS parts around.  A list of all the parts can be found [[here | Parts (Konstruction)]].

Konstruction introduces some key components:
* [Servos & Magnets](#servos--magnets) are similar to items provided by [Infernal Robotics](https://github.com/MagicSmokeIndustries/InfernalRobotics) but are solely implemented in MKS.  They have their own interface that allows very detailed configuration and manipulation.
* [Construction Ports](#construction-ports) resemble and behave like the stock docking with on major exception: They can be fused together to weld two parts together.

See [[Konstruction Vehicle Examples]] for some examples of how the parts can be combined.

## ![servo button](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/servobutton.png) Servos & Magnets

The adjustable Konstruction parts listed below can all be controlled from the Servo GUI. You can access it by pressing the servo icon.

This will open the following window. From here you can control every joint individually. You can also set parts into groups so they can all be controlled together. You set one to master and the rest of the group to slave, and then the whole group will follow the master. All parts have two modes, 'Free' and 'Goal'. In free mode they will move at the set speed until they reach their limit. In goal mode they will move at the set speed towards their set 'Goal'. See the key below for more information.

![servogui](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/MKSWikiPics/Servocontrol.jpg)

1. Minimizes Part Settings
2. Highlight Part
3. Set Master/Slave
4. Set Group Number
5. Set All Parts Free/Goal
6. Stop All Parts
7. Adjustment Name
8. Enter Goal Value
9. Goal Value Currently Set
10. Current Value
11. Change Direction Of Adjustment
12. Set Speed Zero
13. Set Goal/Free
14. Change Speed Negative Direction
15. Current Speed
16. Change Speed Positive Direction

## Construction Ports
The three variants of construction ports (Jr., Regular, and Sr.) behave like the stock ports except that they have a "Compress Parts" option that removes the docks and welds the parts together.  This is extremely handy for orbital ship building.  You can design your large final ship in the VAB, and then break off parts with construction docks to ship into orbit.  Once there, compress the parts and you'll have the ship as if it had been constructed in the VAB as a single piece.

**Note that stock ports and construction ports are _not_ compatible.**

![port1](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port1.png)
![port2](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port2.png)
![port3](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port3.png)

The Constructions Ports have adjustable settings to assist with building stations and bases. The settings control the strength of the magnet in different axis. There is also an option to limit when the dock will engage. This allows you to preset the required orientation and the dock will not engage until the angle requirement is met. The docks can then be 'collapsed' removing both docking ports and re-joining the parts on either side. This can greatly reduce part count when bases and stations are built in small sections.

>The torque setting is how strong the force will twist the whole ship that's being docked into alignment laterally.
>
>The roll setting is how strong the force will roll a ship into the correct docking orientation, i.e. make up match up on both ports.
>
>The range setting is how far away the magnet engages.
>
>The force setting is the overall magnet strength.
>
>The Angle Snap when turned on stops the port from actually engaging until the angle of the port you are docking to matches the setting given.

![magnetdiagram](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/magnet%20diagram.png)


