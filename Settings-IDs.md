### **`Software Version`**

```
VarName              Entity          Description

Version                 0            Software Version
```

The Software `Version` of the liveX has the format `Year` . `Month` . `Release`

For example, the version published in May 2019 has the version number `v19.5.1`  
If another version is published in the same month, it will be `v19.5.2`

You can get the `Version` by combining the fields `v1`, `v2` and `v3`, as **`v1`.`v2`.`v3`**

---

### **`Ignore Warnings`**

```
VarName              Entity          Description

IgnoreWarnings          0            Ignore Warning IDs typed in field s1
```

The Warning IDs typed in the **`s1`** field will be completely ignored by the liveX Software, which means, they will not be logged locally, nor will they be sent over to the cloud.

This can be useful, for example, when you have only one MPPT string connected to the inverter and you do not want to see the `Solar 2 Loss` (ID: `17922`) warning all the time.

The IDs in the **`s1`** field are typed as a `List of Integers` separated by space.  
For example: **`17920 17922 17954`**

***Note**: Reboot is required before changes take effect.*

---

### **`Outputs`**

```
VarName             Entity          Description

BxOutPin               1            Output 1
BxOutPin               2            Output 2
BxOutPin               3            Output 3
BxOutPin               4            Output 4
```

#### Uses Fields:

**`name`** **`mode`** **`v4`** **`v5`** **`v6`** **`s1`**

- **`name`** - (`String`) Label of the Output, displayed in the `GPIO` screen

- **`mode`** - (`Integer`) Can be **`0`** or **`1`**  
  *`IF` **`0`** `->` The `Output` will always stay `LOW`*  
  *`IF` **`1`** `->` The `Output` will be set to `LOW` or `HIGH` according to the `Statement` from field **`s1`***

- **`s1`** - (`String`) Statement that is created using the Local `Service` Menu of the liveX

- **`s4`** - (`Integer | Unit: seconds`) Minimum-Active-Time for the Output.  
  *The minimum amount of time that the Output must stay `HIGH` before it can be turned off (`LOW`). During this time the `Statement` is not being evaluated*

- **`v5`** - (`Integer | Unit: seconds`) Switch-off delay for the Output.  
  *The Statement must be `FALSE` during the entire time, before the Output gets turned off (`LOW`)*

- **`v6`** - (`Integer | Unit: seconds`) Switch-on delay for the Output.  
  *The Statement must be `TRUE` during the entire time, before the Output gets turned on (`HIGH`)*

***Note**: Reboot is required before changes take effect.*

---

### **`Inverter Commands`**

```
VarName               Entity          Description

GridInjection            0            Enable/Disable Grid Injection
BatteryCharging          0            Enable/Disable Battery Charging
BatteryChargingAC        0            Enable/Disable Battery Charging from AC
BatteryDischarging       0            Enable/Disable Battery Discharging to Load
BatteryDischargingAC     0            Enable/Disable Battery Discharging to Grid
```

#### Uses Fields:

**`mode`** **`v4`** **`v5`** **`v6`** **`s1`**

- **`mode`** - (`Integer`) Can be **`0`**, **`1`** or **`2`**  
  *`IF` **`0`** `->` The `Command` will be ignored*  
  *`IF` **`1`** `->` The `Statement` from field `s1` will be evaluated and*  
  *`=> IF Statement returned` **`TRUE`** `->` The `Inverter Setting` will be set to `ENABLED`*  
  *`=> IF Statement returned` **`FALSE`** `->` The `Inverter Setting` will be set to `DISABLED`*  
  *`IF` **`2`** `->` The `Statement` from field `s1` will be evaluated and*  
  *`=> IF Statement returned` **`TRUE`** `->` The `Inverter Setting` will be set to `DISABLED`*  
  *`=> IF Statement returned` **`FALSE`** `->` The `Inverter Setting` will be set to `ENABLED`*

- **`s1`** - (`String`) Statement that is created using the `Service` Menu of the liveX

- **`v4`** - (`Integer | Unit: seconds`) Minimum-Active-Time for the Inverter Setting.  
  *The minimum amount of time that the Inverter Setting must stay `Active` before it can be deactivated. During this time the `Statement` is not being evaluated*

- **`v5`** - (`Integer | Unit: seconds`) Switch-off delay for the Inverter Setting.  
  *The Statement must be `FALSE` during the entire time, before the Inverter Setting gets deactivated*

- **`v6`** - (`Integer | Unit: seconds`) Switch-on delay for the Inverter Setting.  
  *The Statement must be `TRUE` during the entire time, before the Inverter Setting gets activated*

***Note**: Reboot is required before changes take effect.*

---

### **`Winter Charge`**

```
VarName              Entity          Description

WinterCharge           0             Automatic battery charging if not fully charged for certain time
```

**Uses Fields:**

**`v1`** **`v2`** **`v3`** **`v4`** **`v5`**

- **`v1`** - (`Integer`) Charging Current in Amp x0.01 (Example: 5A = 500)  
  *Not applicable for the batterX Home Systems*

- **`v2`** - (`Integer`) Time in seconds without full batteries before starting WinterCharge

- **`v3`** - (`Integer`) Maximum duration of WinterCharge in seconds before WinterCharge stop

- **`v4`** - (`Integer`) Maximum battery voltage in Volt x0.01 before WinterCharge stop

- **`v5`** - (`Integer`) Minimum battery current in Amp x0.01 before WinterCharge stop  
  *Applicable only for the batterX Home Systems*

***Note**: Reboot is required before changes take effect.*

---

### **`Min. Battery State-of-Charge`**

```
VarName              Entity          Description

BatteryMinSoC          0             Minimum Battery State-of-Charge in Hybrid Mode
```

**Uses Fields:**

**`mode`** **`v1`**

- **`mode`** - (`Integer`) Can be **`0`** or **`1`** (Control Off / On)

- **`v1`** - (`Integer`) Min. SoC % (Stop discharging if under) (Can be between 15 and 100 %)

***Note**: Reboot is required before changes take effect.*

---

### **`Inverter Parameters`**

```
VarName             Entity          Description

InverterParameters     0            Inverter DateTime
InverterParameters     1            Flag Status
InverterParameters     2            Energy Distribution
InverterParameters     3            LCD Active Time
InverterParameters     4            Waiting time before grid-connection
InverterParameters     5            Battery Type
InverterParameters     6            Solar Energy Priority
InverterParameters    10            Min. Grid-connected Voltage
InverterParameters    11            Max. Grid-connected Voltage
InverterParameters    12            Min. Grid-connected Frequency
InverterParameters    13            Max. Grid-connected Frequency
InverterParameters    14            Max. Grid-connected Average Voltage
InverterParameters    15            Max. Grid Feed-in Power
InverterParameters    20            Min. PV Input Voltage
InverterParameters    21            Max. PV Input Voltage
InverterParameters    22            Min. MPPT Voltage
InverterParameters    23            Max. MPPT Voltage
InverterParameters    30            Max. Battery Charging Current
InverterParameters    31            Max. Battery Charging Current From AC
InverterParameters    32            Battery Charging Voltage
InverterParameters    33            Battery Discharging Voltage
InverterParameters    34            Max. Battery Discharging Current in Hybrid Mode
```

The `InverterParameters` use only the **`s1`** field to store the **value** or **list of values** (comma separated) of the `Parameter`. These values are displayed in the `Settings` tab of the liveX Service Menu.

- **`Inverter DateTime`** (`Integer`) - *Format: **`YYYYMMDDhhmmss`***


- **`Flag Status`** (`List of Integers`) - **`A,B,C,D,E,F`**  
  *Each Flag can be `0=Disabled` or `1=Enabled`*
  - **`A`** = *`Mute buzzer alarm`*
  - **`B`** = *`Mute buzzer alarm in standby mode`*
  - **`C`** = *`Mute buzzer alarm in battery mode`*
  - **`D`** = *`Wide AC input range`*
  - **`E`** = *`Generator as AC Input (h5/10 only)`*
  - **`F`** = *`N/G Relay Function (h5 only)`*


- **`Energy Distribution`** (`List of Integers`) - **`A,B,C,D,E,F,G`**  
  *Each Flag can be `0=Disabled` or `1=Enabled`*
  - **`A`** = *`Allow battery charging`*
  - **`B`** = *`Allow battery charging from AC`*
  - **`C`** = *`Allow to feed-in to the Grid`*
  - **`D`** = *`Allow battery to discharge when PV is available`*
  - **`E`** = *`Allow battery to discharge when PV is unavailable`*
  - **`F`** = *`Allow battery to feed-in to the Grid when PV is available`*
  - **`G`** = *`Allow battery to feed-in to the Grid when PV is unavailable`*

  
- **`LCD Active Time`**  
  *Value can be **`00`** (Always On), **`01`** (30 seconds), **`02`** (60 seconds), **`10`** (5 minutes) or **`20`** (10 minutes)*


- **`Waiting time before grid-connection`** (`Integer`) - *Unit: **`seconds`***


- **`Battery Type`** (`Integer`)  
  *Value can be **`0`** (Ordinary) or **`1`** (Li-Fe)*


- **`Solar Energy Priority`** (`Integer`)  
  *Value can be **`0`** (Battery Load Grid), **`1`** (Load Battery Grid) or **`2`** (Load Grid Battery)*


- **`Min. Grid-connected Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Max. Grid-connected Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Min. Grid-connected Frequency`** (`Integer`) - *Unit: **`0.01 Hz`***


- **`Max. Grid-connected Frequency`** (`Integer`) - *Unit: **`0.01 Hz`***


- **`Max. Grid-connected Average Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Max. Grid Feed-in Power`** (`Integer`) - *Unit: **`1 W`***


- **`Min. PV Input Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Max. PV Input Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Min. MPPT Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Max. MPPT Voltage`** (`Integer`) - *Unit: **`0.01 V`***


- **`Max. Battery Charging Current`** (`Integer`) - *Unit: **`0.01 A`***


- **`Max. Battery Charging Current from AC`** (`Integer`) - *Unit: **`0.01 A`***


- **`Battery Charging Voltage`** (`List of Integers`) - **`BULK,FLOAT`**
  - **`BULK`** = *`Bulk charging voltage (Unit: 0.01 V)`*
  - **`FLOAT`** = *`Floating charging voltage (Unit: 0.01 V)`*


- **`Battery Discharging Voltage`** (`List of Integers`) - **`CH,RH,CB,RB`**
  - **`CH`** = *`Cut-off voltage when Grid is available (Unit: 0.01 V)`*
  - **`RH`** = *`Re-discharging voltage when Grid is available (Unit: 0.01 V)`*
  - **`CB`** = *`Cut-off voltage when Grid is unavailable (Unit: 0.01 V)`*
  - **`RB`** = *`Re-discharging voltage when Grid is unavailable (Unit: 0.01 V)`*


- **`Max. Battery Discharging Current in Hybrid Mode`** (`Integer`) - *Unit: **`1 A`***

---

### **`E.Meter Injection Mode`**

```
VarName             Entity          Description

InjectionMode          0            Grid Injection Mode
```

**`mode`** - (`Integer`) Injection Mode (Can be **`0`**, **`1`** or **`2`**)  
*`IF` **`0`** `->` OFF*  
*`IF` **`1`** `->` EC-ON1*  
*`IF` **`2`** `->` EC-ON2*

**`v6`** - (`Integer`) Injection Phase (Can be **`0`**, **`1`**, **`2`**, **`3`**)  
*Energy Meter Phase to which the Inverter is connected*  
*This option works only with single-phase Inverters*  

***Note**: Reboot is required before changes take effect.*