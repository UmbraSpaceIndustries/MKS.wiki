<!-- Note to editors: Links may be defined as 'references', with the full URL elsewhere - in this case at the end of the article. -->

# Parts (Konstruction)

Umbra Space Industries introduces it's yellowest venture yet Konstruction! Konstruction adds new parts and game mechanics to KSP centered around base and orbital construction! Build pats or ships, connect them together, and move them around.

Design your assembly in the VAB, cut it up and add ports, reassemble in-situ.

Great for large bases and stations, or building larger vessels in orbit!

   * [KonFabricators and KonStructors](#konfabricators-and-konstructors)
      * [KF-250 KonFabricator](#kf-250-konfabricator)
      * [KS-250-O KonStructor - Orbital Shipyard](#ks-250-o-konstructor)
      * [KS-500-O KonStructor - Orbital Shipyard](#ks-500-o-konstructor)
   * [Construction Ports](#construction-ports)
   * [Part Movers](#pal-part-movers)
      * [Manipulator Claw](#pal-manipulator-claw)
      * [Forklift](#pal-forklift)
      * [Crane](#pal-crane)
      * [Magnetic Coupler](#magnetic-coupler)
      * [Magno-Pad](#magno-pad)
   * [Structural](#pal-structural)
      * [Counterweight](#pal-counterweight)
      * [Humpback Truss](#pal-humpback-truss)
      * [Multi-Mount Truss Segment](#pal-multi-mount-truss-segment)
      * [Truss](#pal-truss)
      * [Ladder](#pal-ladder)
      * [Stabilizer](#pal-stabilizer)
   * [Wheels](#pal-wheels)
      * [Adjustable Wheel (Inline)](#pal-adjustable-wheel-inline)
      * [Adjustable Wheel (Lateral)](#pal-adjustable-wheel-lateral)
      * [Wheel](#pal-wheel)
      * [Mini Wheel](#pal-mini-wheel)
   * [Cradles](#cradle-25m--375m)

## KonFabricators and KonStructors

_Note: These parts are introduced in the [Constellation 2021.03.21.01 Pre-Release](https://github.com/UmbraSpaceIndustries/UmbraSpaceIndustries/releases/tag/2021.03.12.01)_

KonFabricators allow you to create any part and work with it using the stock inventory system while KonStructors allow you to build entire vessels. When paired with [WOLF Hoppers](https://github.com/UmbraSpaceIndustries/MKS/wiki/Parts-(WOLF)#hoppers), they can be used in remarkably compact stations to build large vessels.

### Using KonFabricators

Use the KonFabricator menu to build individual parts. In the dialog,
1. Choose the part Category
2. Choose the specific part
3. If you have enough `MaterialKits`, `SpecializedParts` (and potentially `Alloys`, `Synthetics`, `Robotics`, and/or `Prototypes` in descending order of quantity usually needed), and volume, click the Start KonFabricator! button.

The part instantly appears in the first available stock inventory slot.

### Using KonStructors

Vessels are created using the KonStructor dialog in three easy steps:
1. Select the ship from those available in the VAB or SPH
2. Review the materials required for this build (`MaterialKits`, `SpecializedParts`, `Alloys`, `Synthetics`, `Robotics`, and/or `Prototypes`, in descending order of quantity usually needed)
3. Click the Build! button

After a few seconds, the ship will appear in space near the KonStructor. You can then use local logistics to transfer resources such as `Supplies` or fuel to the new vessel.

There are three parts that provide KonFabricator and KonStructor capabilities

| Part | Description | Cost | Mass(t) | Inventory Slots | Volume (L) | KonFabricator | KonStructor |
|------|:------------|-----:|--------:|:---------------:|-----------:|:-------------:|:-----------:|
| <a name="kf-250-konfabricator">  | **KF-250 KonFabricator**. A small single seat cannister used to build and deconstruct single parts. | 6,800 | 3.661 | 12 | 1200.0 | Yes | No |
| <a name="ks-250-o-konstructor">  | **KS-250-O KonStructor - Orbital Shipyard**. An orbital shipyard for building small to medium ships...in 0rbit! | 56,410 | 8.000 | 12 | 1200.0 | Yes | Yes |
| <a name="ks-500-o-konstructor">  | **KS-500-O KonStructor - Orbital Shipyard**. An orbital shipyard for building any size ships...in 0rbit! | 56,410 | 53.000 | 12 | 1200.0 | | Yes | Yes |

The KF-250 KonFabricator provides two other capabilities:
* Legomatic mode convert `Ore` and `EC` into `MaterialKits`
* Dekonstructor mode allows you to convert the parts in its inventory slots into their basic materials, such as `MaterialKits`, provided you have enough storage for the resulting materials.

## Construction Ports

Konstruction adds the ability to Clamp-O-Tron Jr, Sr, and standard docking ports that allows them to be fused. No additional parts are required. When to ports are docked, use the "Compress Parts" or "Compress Parts (Rotate)". In a puff of smoke, the docks will be removed and the parent parts will be joined together in their place. 

### Legacy Parts
_The following parts are being deprecated and will no longer be included with this mod. This section will be removed at a future date._

| Part | Description | Cost | Mass(t) |
|------|:------------|-----:|--------:| 
| <a name="construction-port-jr"> ![Clamp-O-Tron Construction Port Jr.](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port1.png)  | **Clamp-O-Tron Construction Port Jr.** - Variants of the popular Clamp-O-Tron Docking Ports Jr. that can be compressed for construction, and will snap to 90 degree angles. Dock cannot engage with regular Clamp-O-Tron Docking Ports. | 800 | 0.02 |
| <a name="construction-port-regular"> ![Clamp-O-Tron Construction Port](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port2.png)  | **Clamp-O-Tron Construction Port** - Variants of the popular Clamp-O-Tron Docking Ports that can be compressed for construction, and will snap to 90 degree angles. Dock cannot engage with regular Clamp-O-Tron Docking Ports. | 280 | 0.05 |
| <a name="construction-port-sr"> ![Clamp-O-Tron Construction Port sr.](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Port3.png)  | **Clamp-O-Tron Construction Port Sr.** - Variants of the popular Clamp-O-Tron Docking Ports Sr. that can be compressed for construction, and will snap to 90 degree angles. Dock cannot engage with regular Clamp-O-Tron Docking Ports. | 980 | 0.2 |

See [[Functions (Konstruction)]] for more information.

## PAL Part Movers

| Part | Description | Cost | Mass(t) |
|------|:------------|-----:|--------:| 
| <a name="pal-manipulator-claw"> ![PAL Manipulator Claw](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Grabber.png) | **PAL Manipulator Claw** - A fully articulated manipulator suitable for grasping and moving parts or holding parts in place.  Not for use in retrieving Kerbals. | 750 | 1.25 |
| <a name="pal-forklift"> ![PAL Forklift](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/fork.png) | **PAL Forklift** - An articulated forklift useful for transporting large parts. | 750 | 1.25 |
| <a name="pal-crane"> ![PAL Crane](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/Crane.png) | **PAL Crane** - A mobile crane with integrated magnet for getting stuff from here to there! | 750 | 1.25 |
| <a ame="magnetic-coupler">  ![PAL Magnetic Coupler](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/magnet.png) | **Magnetic Coupler** - This module features a powerful electromagent in its undercarriage, useful for securing and transporting large or bulky parts. | 200 | 1.00 |
| <a name="magno-pad"> ![PAL Magno-Pad](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/magpad.png) | **Magno Pad** - A specialized pad used when you want your magnets to target a specific point on a vessel. See [Servos & Magnets][servo-mag] for more info . . . | 200 | 0.10

## PAL Structural

| Part | Description | Cost | Mass |
|------|:------------|-----:|-----:| 
| <a name="pal-counterweight"> ![PAL Counterweight](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/counter.png) | **PAL Counterweight** - An inline counterweight for your konstruction vehicles.  Can be loaded and unloaded in-situ with local material (i.e. space rocks and space dirt!) | 200 | 3.25 |
| <a name="pal-humpback-truss"> ![PAL Humpback Truss](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/humpback.png) | **PAL Humpback Truss** - An open-frame elevated short truss segment to allow higher mounting points for winches, couplers, etc. | 200 | 0.50 |
| <a name="pal-multi-mount-truss-segment"> ![PAL Multi-Mount Truss Segment](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/multimount.png) | **PAL Multi-Point Truss Segment** - A short truss segment with both upper and lower side mounting points for more konstruction goodness! | 200 | 0.30 |
| <a name="pal-truss"> ![PAL Truss Segment](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/truss.png) | **PAL Truss** - This large, structural truss can be used to attach various konstruction parts. | 200 | 0.60 |
| <a name="pal-ladder"> ![PAL Ladder](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/ladders.png) | **PAL Ladder** - An extra long ladder suitable for climbing onto PAL-based konstruction vehicles. | 750 | 0.05 |
| <a name="pal-stabilizer"> ![PAL Stabilizer](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/stabalizer.png) | **PAL Stabilizer** - A deployable stabilizer that can be raised and lowered, as well as extended for horizontal stability. | 750 | 1.25 |

## PAL Wheels

| Part | Description | Cost | Mass |
|------|:------------|-----:|-----:| 
| <a name="pal-adjustable-wheel-inline"> ![PAL Adjustable Wheel In](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/adjustin.png) | **PAL Adjustable Wheel (Inline)** - A ruggedized all-terrain wheel, can be stowed when not in use. | 750 | 1.25 |
| <a name="pal-adjustable-wheel-lateral"> ![PAL Adjustable Wheel](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/adjustlat.png) | **PAL Adjustable Wheel (Lateral)** - A ruggedized all-terrain wheel, can be stowed when not in use. | 750 | 1.25 |
| <a name="pal-wheel"> ![PAL Adjustable Wheel](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/wheelret.png) | **PAL Wheel** - A ruggedized all-terrain wheel, can be stowed when not in use. | 750 | 1.25 |
| <a name="pal-mini-wheel"> ![PAL Adjustable Wheel](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/wheel.png) | **PAL Mini Wheel** - A smaller version of the PAL's ruggedized all terrain wheel | 750 | 0.50 |

## Cradle (2.5m & 3.75m)
| Part | Description | Cost | Mass |
|------|:------------|-----:|-----:| 
| ![Cradle (2.5m & 3.75m)](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/cradle.png) | **Cradle (2.5m)** - A platform suitable for horizontally deploying 2.5m & 3.75 modules. Includes independently adjustable stabilizers. | 200 | 0.50 |
| ![Cradle (2.5m & 3.75m)](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/Konstruction%20Parts/cradle.png) | **Cradle (3.75m)** - A platform suitable for horizontally deploying 2.5m & 3.75 modules. Includes independently adjustable stabilizers. | 200 | 1.50 |

[servo-mag]: https://github.com/BobPalmer/MKS/wiki/Konstruction-Guide-:-Servos,-Magnets-&-Docking-Ports