### **`Control Switches`**

```
type                 entity      text1                       text2

0x5100 (20736)          0        Switch Number 1|2|3|4       0=OFF 1=ON 2=TOGGLE
```

Using this Command you can turn On/Off the Switches.

#### Command Example

`type = 20736` `entity = 0` `text1 = 3` `text2 = 1`

This command will turn `Switch 3` **`ON`**

***Deprecation Notice**: The ability to disable logging data to the cloud will be removed soon.*

---

### **`Control Outputs`**

```
type                 entity      text1                       text2

0x5101 (20737)          0        Output Number 1|2|3|4       0=OFF 1=ON 2=AUTO
```

Using this Command you can turn On/Off the Outputs.

#### Command Example

`type = 20737` `entity = 0` `text1 = 3` `text2 = 1`

This command will turn `Output 3` **`ON`**

---

### **`Control Inverter Commands`**

```
type                 entity      text1                       text2

0x5102 (20738)          0        Parameter Number 1|2|3|4    0=OFF 1=ON 2=AUTO
                                 1 = GridInjection
                                 2 = BatteryCharging
                                 3 = BatteryChargingAC
                                 4 = BatteryDischarging
```

Using this Command you can change the predefined Inverter Parameters.

#### Command Example

`type = 20738` `entity = 0` `text1 = 3` `text2 = 1`

This command will turn `BatteryChargingAC` **`ON`**

---

### **`Setting Inverter Parameters`**

```
type                 entity      text2               Description

0x5E00 (24064)          0        YYMMDDhhmmss        Set Inverter DateTime
0x5E01 (24065)          0        flag,state          Set Flag Status
0x5E02 (24066)          0        flag,state          Set Energy Distribution
0x5E03 (24067)          0        val                 Set LCD Active Time
0x5E04 (24068)          0        val                 Waiting time before grid-connection
0x5E05 (24069)          0        val                 Set Battery Type
0x5E06 (24070)          0        val                 Set Solar Energy Priority
0x5E10 (24080)          0        val                 Set Min. Grid-connected Voltage
0x5E11 (24081)          0        val                 Set Max. Grid-connected Voltage
0x5E12 (24082)          0        val                 Set Min. Grid-connected Frequency
0x5E13 (24083)          0        val                 Set Max. Grid-connected Frequency
0x5E14 (24084)          0        val                 Set Max. Grid-connected Average Voltage
0x5E15 (24085)          0        val                 Set Max. Grid Feed-in Power
0x5E20 (24096)          0        val                 Set Min. PV Input Voltage
0x5E21 (24097)          0        val                 Set Max. PV Input Voltage
0x5E22 (24098)          0        val                 Set Min. MPPT Voltage
0x5E23 (24099)          0        val                 Set Max. MPPT Voltage
0x5E30 (24112)          0        val                 Set Max. Battery Charging Current
0x5E31 (24113)          0        val                 Set Max. Battery Charging Current From AC
0x5E32 (24114)          0        bulk,float          Set Battery Charging Voltage
0x5E33 (24115)          0        CH,RH,CB,RB         Set Battery Discharging Voltage
0x5E34 (24116)          0        val                 Set Max. Battery Discharging Current in Hybrid Mode
```

- **`Set Inverter DateTime`** (`Integer`) - *Format: **`YYMMDDhhmmss`***
  - Example: *`type = 24064` `entity = 0` `text2 = 180810145530`*  
    *This command will set the Inverter DateTime to 2018-08-10 14:55:30*


- **`Set Flag Status`** (`Char, Integer`)
  - **`flag`**
    - **`A`** = *`Mute buzzer alarm`*
    - **`B`** = *`Mute buzzer alarm in standby mode`*
    - **`C`** = *`Mute buzzer alarm in battery mode`*
    - **`D`** = *`Wide AC input range`*
    - **`E`** = *`Generator as AC Input (h5/10 only)`*
    - **`F`** = *`N/G Relay Function (h5 only)`*
  - **`state`**
    - **`1`** = *`Enable`*
    - **`0`** = *`Disable`*
  - Example: *`type = 24065` `entity = 0` `text2 = C,1`*  
    *This command will mute the buzzer alarm when inverter in battery mode*


- **`Set Energy Distribution`** (`Char, Integer`)  
  - **`flag`**
    - **`A`** = *`Allow battery charging`*
    - **`B`** = *`Allow battery charging from AC`*
    - **`C`** = *`Allow to feed-in to the Grid`*
    - **`D`** = *`Allow battery to discharge when PV is available`*
    - **`E`** = *`Allow battery to discharge when PV is unavailable`*
    - **`F`** = *`Allow battery to feed-in to the Grid when PV is available`*
    - **`G`** = *`Allow battery to feed-in to the Grid when PV is unavailable`*
  - **`state`**
    - **`1`** = *`Enable`*
    - **`0`** = *`Disable`*
  - Example: *`type = 24066` `entity = 0` `text2 = B,1`*  
    *This command will allow battery charging from AC*


- **`Set LCD Active Time`**
  - *Value can be **`00`** (Always On), **`01`** (30 seconds), **`02`** (60 seconds), **`10`** (5 minutes) or **`20`** (10 minutes)*
  - Example: *`type = 24067` `entity = 0` `text2 = 02`*  
  *This command will set the LCD Active Time to 60 seconds*


- **`Waiting time before grid-connection`** (`Integer`) - *Unit: **`1 second`***
  - Example: *`type = 24068` `entity = 0` `text2 = 60`*  
    *This command will set the waiting time before grid-connection to 60 seconds*


- **`Set Battery Type`**
  - *Value can be **`0`** (Ordinary) or **`1`** (Li-Fe)*
  - Example: *`type = 24069` `entity = 0` `text2 = 1`*  
    *This command will set the battery-type to Li-Fe*


- **`Set Solar Energy Priority`**
  - *Value can be **`0`** (Battery Load Grid), **`1`** (Load Battery Grid) or **`2`** (Load Grid Battery)*
  - Example: *`type = 24070` `entity = 0` `text2 = 1`*  
    *This command will set the solar energy priority to Load-Battery-Grid*


- **`Set Min. Grid-connected Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24080` `entity = 0` `text2 = 18400`*  
    *This command will set the min. grid-connected voltage to 184 V*


- **`Set Max. Grid-connected Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24081` `entity = 0` `text2 = 26450`*  
    *This command will set the max. grid-connected voltage to 264.5 V*


- **`Set Min. Grid-connected Frequency`** (`Integer`) - *Unit: **`0.01 Hz`***
  - Example: *`type = 24082` `entity = 0` `text2 = 4748`*  
    *This command will set the min. grid-connected frequency to 47.48 Hz*


- **`Set Max. Grid-connected Frequency`** (`Integer`) - *Unit: **`0.01 Hz`***
  - Example: *`type = 24083` `entity = 0` `text2 = 5150`*  
    *This command will set the max. grid-connected frequency to 51.5 Hz*


- **`Set Max. Grid-connected Average Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24084` `entity = 0` `text2 = 25300`*  
    *This command will set the max. grid-connected average voltage to 253 V*


- **`Set Max. Grid Feed-in Power`** (`Integer`) - *Unit: **`1 W`***
  - Example: *`type = 24085` `entity = 0` `text2 = 3500`*  
    *This command will set the max. grid feed-in power to 3500 W*


- **`Set Min. PV Input Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24096` `entity = 0` `text2 = 20000`*  
    *This command will set the min. PV input voltage to 200 V*


- **`Set Max. PV Input Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24097` `entity = 0` `text2 = 90000`*  
    *This command will set the max. PV input voltage to 900 V*


- **`Set Min. MPPT Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24098` `entity = 0` `text2 = 25000`*  
    *This command will set the min. MPPT voltage to 250 V*


- **`Set Max. MPPT Voltage`** (`Integer`) - *Unit: **`0.01 V`***
  - Example: *`type = 24099` `entity = 0` `text2 = 85000`*  
    *This command will set the max. MPPT voltage to 850 V*


- **`Set Max. Battery Charging Current`** (`Integer`) - *Unit: **`0.01 A`***
  - Example: *`type = 24112` `entity = 0` `text2 = 1500`*  
    *This command will set the max. battery charging current to 15 A*


- **`Set Max. Battery Charging Current From AC`** (`Integer`) - *Unit: **`0.01 A`***
  - Example: *`type = 24113` `entity = 0` `text2 = 1000`*  
    *This command will set the max. battery charging current from AC to 10 A*


- **`Set Battery Charging Voltage`** (`Integer, Integer`) - *Unit: **`0.01 V`***
  - **`bulk`** = *`Bulk charging voltage (Unit: 0.01 V)`)*
  - **`float`** = *`Floating charging voltage (Unit: 0.01 V)`)*
  - Example: *`type = 24114` `entity = 0` `text2 = 5600,5400`*  
    *This command will set the bulk charging voltage to 56 V and the floating charging voltage to 54 V*


- **`Set Battery Discharging Voltage`** (`Integer, Integer, Integer, Integer`) - *Unit: **`0.01 V`***
  - **`CH`** = *`Cut-off voltage when Grid is available (Unit: 0.01 V)`*
  - **`RH`** = *`Re-discharging voltage when Grid is available (Unit: 0.01 V)`*
  - **`CB`** = *`Cut-off voltage when Grid is unavailable (Unit: 0.01 V)`*
  - **`RB`** = *`Re-discharging voltage when Grid is unavailable (Unit: 0.01 V)`*
  - Example: *`type = 24115` `entity = 0` `text2 = 4800,5400,4200,4800`*  
    *This command will set cut-off and re-discharging voltages to 48V / 54V in hybrid mode and 42V / 48V when grid is unavailable*


- **`Set Max. Battery Discharging Current in Hybrid Mode`** (`Integer`) - *Unit: **`1 A`***
  - Example: *`type = 24116` `entity = 0` `text2 = 125`*  
    *This command will set the max. battery discharging current in hybrid mode to 125 A*

---

### **`Restart BatterX Program`**

```
type                 entity      text1                       text2

0x51A1 (20897)          0
```

This command will kill and then automatically restart the batterX Program.

#### Command Example

`type = 20897` `entity = 0`

---

### **`Refresh Settings`**

```
type                 entity      text1                       text2

0x51A0 (20896)          0
```

This command will resend/upload the settings table to the Cloud.  
***Intended for use only by the batterX Portal.***

#### Command Example

`type = 20896` `entity = 0`