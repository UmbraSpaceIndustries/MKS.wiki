**UKS Part Stats & Conversion Ratios**

_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#ps-overview)
* [UKS MK-II](#MKII)                                                            
* [UKS MK-II with TAC-LS](#tac)
   

## <a name="ps-overview">Overview
This page list the stats for all UKS Part modules, including mass, storage capacity, as well as conversion ratios for any converters on the parts. 

For a Description of the parts and their usage, please see the appropriate part page for [MK-II](https://github.com/BobPalmer/MKS/wiki/WIP-MK-II-Parts), MK-III, or MK-V parts.

For a detailed description of Life Support functions please see the  [[Life Support|Life Support]] to understand how Kerbal life support works within UKS.

Players should also review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand more on how converters operate in UKS.

---

## <a name="MKII">UKS MK-II Parts

UKS MK-II are 2.5m parts and all modules have a ground base design (MKS) and an orbital design (OKS). All stats and conversion ratios for the MK-II parts are the same for OKS & MKS versions unless specified otherwise. 

For a description of these parts please see the Mk-II parts page.

---

#<a name="ps-pioneer">Pioneer Module
* Capacity: 2; Workspace 1; Living space: 0
* Data 500; Science 500; Data/Science Conversion: 5:1
* Mass: Default=4.507t *Empty=3.751t *Full Machinery=11.311t
  *Full Machinery & Organics=11.811t
* Cost: Default=6,060 *Empty=2,900 *Full Machinery=34,500 *Full Machinery & Organics=34,750

MKS and OKS versions are functionally identical.

**Greenhouse Converter Production **(at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 6           |
Mulch          | 0.0002      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000
Organics       | 0           | 500
Mulch          | 0           | 500

---
# <a name="ps-pdu">Power Distribution Unit
* Capacity: 2; Workspace 1; Living space: 0
* Mass:=8.244t
* Cost:=215,250

MKS and OKS versions are functionally identical.

**PDU Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  |             | 1,500
EnrichedUranium | 0.0000075   |
DepletedUranium |             | 0.0000050
XenonGas        |             | 0.000025

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 120,000     | 120,000
EnrichedUranium | 250         | 250
DepletedUranium | 0           | 250
XenonGas        | 0           | 250

---
# <a name="ps-habitation">OKS Habitation Ring
* Capacity: 10; Workspace 0; Living space: 10
* Mass:=1.251t
* Cost:=4,000

---
# <a name="ps-workspace">Workspace Modules

Inflatable Workspace Modules vary from MKS to OKS.

# OKS Inflatable Workspace Module
* Capacity: 0; Workspace 4; Living space: 0
* Mass:=1.251t
* Cost:=4,000

# MKS Workspace Module
* Capacity: 1; Workspace 2; Living space: 0

---
# <a name="ps-aeroponics">Aeroponics Module
* Capacity: 2; Workspace 1; Living space: 0
* Mass: Default=2.007t *Empty=1.251t *Full Machinery=8.811t
* Cost: Default=12,500 *Empty=9,400 *Full Machinery=41,750

MKS and OKS versions are functionally identical. Except for the Cultivator converters as noted below. 

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Mulch          | 0.00005     |
Organics       |             | 0.000045
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Agroponics Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Mulch          | 0.00005     |
Fertilizer     | 0.0000025   |
Organics       |             | 0.0000525
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Cultivator Converter Production (MKS Version)** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.0005      |
Substrate      | 0.0005      |
Organics       |             | 0.00005
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Cultivator Converter Production (OKS Version)** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.000625    |
Substrate      | 0.000625    |
Organics       |             | 0.00005
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
# <a name="ps-kerbitat">Kerbitat Module
* Capacity: 2; Workspace 1; Living space: 0
* Mass: Default=2.007t *Empty=1.251t *Full Machinery=8.811t
* Cost: Default=12,500 *Empty=9,400 *Full Machinery=41,000

MKS and OKS versions are functionally identical.

**Habitat Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Organics       | 0.0001      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
# <a name="ps-agricultural">OKS Agricultural Module
* Capacity: 0; Workspace 0; Living space: 0
* Mass:=1.251t
* Cost:=16,699

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
Organics        | 0           | 1,000
Water           | 0           | 1,000
Substrate       | 0           | 1,000
Fertilizer      | 0           | 1,000
Mulch           | 0           | 1,000

---

## <a name="tac">MK-II converter TAC-LS Conversion rates

**NOTE:** The following conversions are only added when TAC Life Support is installed.

# <a name="tac-pioneer">Pioneer Module with TAC-LS

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 6              |
Waste          | 0.000006157408 |
WasteWater     | 0.00005699074  |
CarbonDioxide  | 0.005920515596 |
Food           |                | 0.000033854166
Water          |                | 0.000022376158
Oxygen         |                | 0.003427075124
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

# <a name="tac-aeroponics">Aeroponics Module with TAC-LS

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0.000001539352 |
WasteWater     | 0.000014247686 |
CarbonDioxide  | 0.001480128898 |
Organics       |                | 0.000045
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

**Agroponics Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0.000001539352 |
WasteWater     | 0.000014247686 |
CarbonDioxide  | 0.001480128898 |
Fertilizer     | 0.0000025      |
Organics       |                | 0.0000525
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

# <a name="tac-kerbitat">Kerbitat Module

**Habitat Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 6              |
Organics       | 0.0001         |
Food           |                | 0.000033854166
Water          |                | 0.000022376158
Oxygen         |                | 0.003427075124
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation




The same process can be achieved with the [[MK-V Agricultural Module|MK-V – Exploration#MKV_AgModule]] but with higher consumption/production.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0,000003078704 |
WasteWater     | 0,00002849537  |
CarbonDioxide  | 0,002960257798 |
Organics       |                | 0,000075
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation




