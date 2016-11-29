There are three modules that produce `Supplies`: the Ranger Agricultural Module, the Duna Agricultural Module, and the Tundra Agriculture Module.  Each one has different converters available for producing `Supplies`
* Agroponics = `Fertilizer` + `Mulch`
* Cultivator(D) = `Fertilizer` + `Water` + `Dirt`
* Cultivator(@) = `Fertilizer` + `Water` + `Substrate`

All the converters require `ElectricCharge` and `Machinery`.

The following table shows how they compare.  Numbers are in units per day.

    Module    |   Converter   | Supplies Out |   EC    | Machinery |  Water | Fertilizer | Mulch  |  Dirt  | Substrate |
:-------------|---------------|-------------:|--------:|----------:|-------:|-----------:|-------:|-------:|----------:|
Ranger        | Agroponics    |       120.48 | 240,840 |      0.22 |   0.00 |      10.98 | 109.50 |   0.00 |      0.00 |
Ranger        | Cultivator(D) |         9.24 | 472,392 |      0.22 | 216.00 |       0.92 |   0.00 | 216.00 |      0.00 |
Ranger        | Cultivator(S) |        21.72 | 436,752 |      0.22 | 216.00 |       2.16 |   0.00 |   0.00 |    216.00 |
Duna          | Agroponics    |        30.90 |  61,776 |      0.04 |   0.00 |       3.00 |  28.08 |   0.00 |      0.00 |
Duna          | Cultivator(D) |         2.40 | 121,392 |      0.04 |  54.00 |       0.24 |   0.00 |  54.00 |      0.00 |
Duna          | Cultivator(S) |         5.64 | 118,584 |      0.04 |  56.16 |       5.36 |   0.00 |   0.00 |     56.16 |
Tundra(2.5m)  | Agroponics    |        49.92 |  99,792 |      0.04 |   0.00 |       4.56 |  45.36 |   0.00 |      0.00 |
Tundra(2.5m)  | Cultivator(D) |         3.90 | 198,720 |      0.04 |  97.20 |       0.39 |   0.00 |  97.20 |      0.00 |
Tundra(2.5m)  | Cultivator(S) |         9.30 | 195,912 |      0.04 |  92.88 |       0.93 |   0.00 |   0.00 |     92.88 |
Tundra(3.75m) | Agroponics    |        89.10 | 178,200 |      0.17 |   0.00 |       8.10 |  81.00 |   0.00 |      0.00 |
Tundra(3.75m) | Cultivator(D) |         6.78 | 347,760 |      0.17 | 170.10 |       0.68 |   0.00 | 170.10 |      0.00 |
Tundra(3.75m) | Cultivator(S) |        15.96 | 198,720 |      0.17 | 159.84 |       1.60 |   0.00 |   0.00 |    159.84 |



