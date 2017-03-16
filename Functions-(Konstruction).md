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

The Constructions Ports have adjustable settings to assist with building stations and bases.
The settings control the strength of the magnet in different axis and there is also an option to limit when the dock will engage. This allows you to preset the required orientation and the dock will not engage until the angle requirement is met. The docks can then be 'collapsed' removing both docking ports and re-joining the parts on either side. This can greatly reduce part count when bases and stations are built in small sections.

In its simplest usage without "Angle Snap" enabled and with the default settings, the construction ports behave like regular docking ports: they "acquire" and start magnetically attracting each other when they are within a certain distance of each other(default: 0.5m).

It is up to you to ensure that the roll orientation is correct, because this alignment will persist even after you have permanently connected the two Vessels.

Once you have docked the craft as desired, click the "Compress Parts" button in the right-click Menu. This will make the docking ports disappear and join the two vessels together at the nodes where the docking ports were previously attached.

## Advanced Construction Port Usage

There are several options and tricks that you can use to make construct your bases and stations just the way you want to.

For that, it is best to understand that during Docking and Construction, the Ports undergo several stages:

1. Ready: This is how your docking ports start out, before they have seen any of their friends. They are ready to mate.
2. Acquire: Starts when your docking ports move into close proximity. The actual distance when the ports start acquiring is configurable with the "Port Range" setting (see below), and is 0.5m by default. In this state, the ports apply magnetic forces to each other, such as pulling closer, aligning the axes and rolling to the correct snap (if enabled).
3. Docked: once the ports start touching each other and are aligned, they become docked. In this state, the two vessels are connected, but the docking port parts are still there. From this state, you can "compress" the parts, to make them disappear and create a new connection. Note that when "Angle Snap" is turned on, the ports will not dock until they are aligned at a certain angle to each other (see below), even if they are kissing.
4. Disengage: After undocking, your ports go into this state to signal that they want to stop being docked now. In this state, they do not apply forces to each other, and they can not be docked. Ports in this state should revert back to the "Ready" state after you moved away a little bit (about 1m, according to tests). Alternatively, you can click the "Reset Acquire" button, to manually jump them into the Ready state, even if they are still within close proximity to each other.

### Angle Snap

### Compress Parts (Rotate)

Todo: it would be nice if someone could help out here and describe what this does :)

### Settings

#### Torque

The torque setting is how strong the force will twist the whole ship that's being docked into alignment laterally.

#### Roll

The roll setting is how strong the force will roll a ship into the correct docking orientation, i.e. make up match up on both ports.

#### Range 

The range setting is how far away the magnet engages.

#### Force

The force setting is the overall magnet strength.

#### Angle

The Angle Snap when turned on stops the port from actually engaging until the angle of the port you are docking to matches the setting given.

![magnetdiagram](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/magnet%20diagram.png)


