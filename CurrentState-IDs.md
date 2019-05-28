### **`Grid / Input - Inverter`**

```
Description             type            entity      Unit

Voltage L1              0x111 (273)     1           0.01 V
Voltage L2              0x112 (274)     1           0.01 V
Voltage L3              0x113 (275)     1           0.01 V
Current L1              0x131 (305)     1           0.01 A
Current L2              0x132 (306)     1           0.01 A
Current L3              0x133 (307)     1           0.01 A
Power L1                0x151 (337)     1           1    W
Power L2                0x152 (338)     1           1    W
Power L3                0x153 (339)     1           1    W
Power Total             0x161 (353)     1           1    W
Frequency               0x162 (354)     1           0.01 Hz
```

---

### **`Grid / Input - Energy Meter`**

```
Description             type            entity      Unit

Voltage L1              0xB11 (2833)    0           0.01 V
Voltage L2              0xB12 (2834)    0           0.01 V
Voltage L3              0xB13 (2835)    0           0.01 V
Current L1              0xB31 (2865)    0           0.01 A
Current L2              0xB32 (2866)    0           0.01 A
Current L3              0xB33 (2867)    0           0.01 A
Power L1                0xB51 (2897)    0           1    W
Power L2                0xB52 (2898)    0           1    W
Power L3                0xB53 (2899)    0           1    W
Power Total             0xB61 (2913)    0           1    W
Frequency               0xB62 (2914)    0           0.01 Hz
```

---

### **`Unprotected Load`**

```
Description             type            entity      Unit

Power L1                0xB51 (2897)    2           1    W
Power L2                0xB52 (2898)    2           1    W
Power L3                0xB53 (2899)    2           1    W
Power Total             0xB61 (2913)    2           1    W
```

---

### **`Protected Load`**

```
Description             type            entity      Unit

Voltage L1              0x511 (1297)    1           0.01 V
Voltage L2              0x512 (1298)    1           0.01 V
Voltage L3              0x513 (1299)    1           0.01 V
Current L1              0x531 (1329)    1           0.01 A
Current L2              0x532 (1330)    1           0.01 A
Current L3              0x533 (1331)    1           0.01 A
Power L1                0x551 (1361)    1           1    W
Power L2                0x552 (1362)    1           1    W
Power L3                0x553 (1363)    1           1    W
Power Total             0x561 (1377)    1           1    W
Frequency               0x562 (1378)    1           0.01 Hz
```

---

### **`Battery`**

```
Description             type            entity      Unit

Voltage Minus-N         0x411 (1041)    1           0.01 V
Voltage Plus-N          0x412 (1042)    1           0.01 V
Current Minus           0x421 (1057)    1           0.01 A
Current Plus            0x422 (1058)    1           0.01 A
Capacity Minus %        0x431 (1073)    1           1    %
Capacity Plus %         0x432 (1074)    1           1    %
Power Total             0x461 (1121)    1           1    W
```

---

### **`Solar`**

```
Description             type            entity      Unit

Voltage X-1             0x611 (1553)    X           0.01 V
Voltage X-2             0x612 (1554)    X           0.01 V
Voltage X-3             0x613 (1555)    X           0.01 V
Voltage X-4             0x614 (1556)    X           0.01 V
Current X-1             0x621 (1569)    X           0.01 A
Current X-2             0x622 (1570)    X           0.01 A
Current X-3             0x623 (1571)    X           0.01 A
Current X-4             0x624 (1572)    X           0.01 A
Power X-1               0x651 (1617)    X           1    W
Power X-2               0x652 (1618)    X           1    W
Power X-3               0x653 (1619)    X           1    W
Power X-4               0x654 (1620)    X           1    W
Power X Total           0x661 (1633)    X           1    W
Power Total             0x662 (1634)    0           1    W
```

---

### **`External Solar - Energy Meter`**

```
Description             type            entity      Unit

Power L1                0xB51 (2897)    3           1    W
Power L2                0xB52 (2898)    3           1    W
Power L3                0xB53 (2899)    3           1    W
Power Total             0xB61 (2913)    3           1    W
```

---

### **`Bus`**

```
Description             type            entity      Unit

Voltage Minus-N         0x311 (785)     1           0.01 V
Voltage Plus-N          0x312 (786)     1           0.01 V
Current Minus           0x321 (801)     1           0.01 A
Current Plus            0x322 (802)     1           0.01 A
```

---

### **`Inputs / Outputs / Switches / Commands`**

```
Description                 type            entity      Unit

Input 1 State               0x911 (2321)    1           0 / 1 (Off/On)
Input 2 State               0x911 (2321)    2           0 / 1 (Off/On)
Input 3 State               0x911 (2321)    3           0 / 1 (Off/On)
Input 4 State               0x911 (2321)    4           0 / 1 (Off/On)

Switch 1 State              0x915 (2325)    1           0 / 1 (Off/On)
Switch 2 State              0x915 (2325)    2           0 / 1 (Off/On)
Switch 3 State              0x915 (2325)    3           0 / 1 (Off/On)
Switch 4 State              0x915 (2325)    4           0 / 1 (Off/On)

Output 1 State              0x921 (2337)    1           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
Output 2 State              0x921 (2337)    2           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
Output 3 State              0x921 (2337)    3           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
Output 4 State              0x921 (2337)    4           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)

GridInjection State         0x9A1 (2465)    1           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
BatteryCharging State       0x9A1 (2465)    2           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
BatteryChargingAC State     0x9A1 (2465)    3           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
BatteryDischarging State    0x9A1 (2465)    4           0 / 1 / 10 / 11 (Off / On / Forced-Off / Forced-On)
```

---

### **`Other`**

```
Description                 type             entity      Unit

Internal Temperature        0x171  (369)     1           1 °C

PFC Status                  0x6001 (24577)   1           0 / 1
Boost Status                0x6002 (24578)   1           0 / 1
ECO Mode Status             0x6003 (24579)   1           0 / 1 / 2 / 3
WinterCharge Status         0x6006 (24582)   1           Seconds until activation

CloudStream Timestamp       0x6FFF (28671)   1

BatteryDischarging State    0x69A1 (27041)   4           0 / 1 / 10 / 11
(Before SoC Control)
```
