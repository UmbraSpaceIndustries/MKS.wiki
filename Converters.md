#Converters

Whenever a part changes one resource into another, it's using a converter.  Some have only one, while some have up to three.  This page will explain all the different converters, and help you understand their relationships.  For an at-a-glance mathematical reference, please see [this sheet](https://docs.google.com/spreadsheets/d/1CBh6OPvjKjI6SW3rmLt14mUWgv9FEbdCsMQ7PTXK7XU/edit?usp=sharing) maintained by SirReality off-site.

##Life Support
Some converters will help your Kerbals live longer by making `Supplies` for them via multiple methods, but always needing `Fertilizer`.  Nom-O-Matics directly back-convert `Mulch` into `Supplies`, Agriculture/Agriponics use `Dirt` and `Machinery`, while Aeroponics uses `Substrate`, `Water`, and `Machinery`.  The charts below details the parts capable of these reactions.  For Reference, Kerbals themselves convert 0.00075 `Supplies` into `Fertilizer` each second (or 16.2 per 6-hour day).

Part|-EC|+Supplies|-Mulch|-Fertilizer|-Substrate & Water|-Dirt|Machinery-> Recyclables   
---|---|---|---|---|---|---|---|---|--- |--- 
Nom-O-Matic 5000|5|0.001275|0.001125|0.00015
Nom-O-Matic 25000|20|0.0051|0.0045|0.0006
MK-V Agriculture|3|0.00225|0.0020|0.00025||0.01|0.00001
OKS Agriculture|6|0.00045|0.00040|0.0005||0.01|0.00002
UKS Aeroponics|12|0.00250||0.000025|0.005||0.000001

And here's that same chart in daily use:  

Part|-EC|+Supplies|-Mulch|-Fertilizer|-Substrate & Water|-Dirt|Machinery-> Recyclables   
---|---|---|---|---|---|---|---|---|---|--- 
Nom-O-Matic 5000|108,000|27.54|24.3|3.24
Nom-O-Matic 25000|432,000|110.6|97.2|12.96
MK-V Agriculture|64,800|48.6|43.2|5.4||216|0.216
OKS Agriculture|129,600|9.72|8.64|10.8||216|0.432
UKS Aeroponics|259,200|54||0.54|108||0.0216

