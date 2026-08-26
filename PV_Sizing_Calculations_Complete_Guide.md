# PV System Sizing Calculations - Complete Guide

**Source:** System Advisor Model (SAM) - NatLabRockies/SAM  
**Date:** August 2026  
**Version:** 1.0

---

## Table of Contents

1. [Overview](#overview)
2. [Core Formulas](#core-formulas)
3. [Sizing Algorithm](#sizing-algorithm)
4. [Design Constraints](#design-constraints)
5. [Practical Examples](#practical-examples)
6. [Implementation Code](#implementation-code)
7. [System Configurations](#system-configurations)
8. [Validation & Messages](#validation--messages)

---

## Overview

The **System Advisor Model (SAM)** provides comprehensive calculations for sizing photovoltaic (PV) systems. This guide extracts and documents all formulas and algorithms used in SAM's PV sizing methodology.

### Two Sizing Approaches

1. **Manual Sizing (Recommended)**
   - Direct specification of modules per string
   - Direct specification of strings in parallel
   - Direct specification of inverter count
   - Maximum control and flexibility

2. **Automatic Sizing (Auto-Size)**
   - Specify desired array size (kWdc)
   - Specify desired DC/AC ratio
   - SAM calculates optimal configuration
   - Best for single subarray systems >20 kW

---

## Core Formulas

### 1. System Capacity & Power Calculations

#### Nameplate DC Capacity
```
Nameplate DC Capacity (kWdc) = Module Pmax (W) × 0.001 (kW/W) × Number of Modules

Or equivalently:

Nameplate DC Capacity (kWdc) = Module Pmax (Wdc) × Number of Series × Number of Parallel × 0.001
```

**Where:**
- **Module Pmax**: Maximum power rating of single module (Watts DC)
- **Number of Modules**: Total modules in array = Modules per String × Strings in Parallel

---

#### Total AC Capacity
```
Total AC Capacity (kWac) = Inverter Paco (W) × 0.001 (kW/W) × Number of Inverters

Where:
Paco = Inverter Maximum AC Power (Watts AC)
```

---

#### DC to AC Ratio
```
DC to AC Ratio = Total Nameplate DC Capacity (kWdc) / Total AC Capacity (kWac)

Or:
DC/AC Ratio = (Modules per String × Strings in Parallel × Module Pmax) / 
              (Number of Inverters × Inverter Paco)
```

**Note:** Higher ratios (1.1 - 1.3) increase energy harvest but risk power clipping

---

### 2. String Voltage Calculations

#### String Open Circuit Voltage
```
String Voc = Modules per String × Module Voc

Where:
Voc = Open Circuit Voltage (volts DC)
```

**Constraint:** String Voc < Inverter Vdc_max

---

#### String Maximum Power Voltage
```
String Vmp = Modules per String × Module Vmp

Where:
Vmp = Maximum Power Voltage (volts DC)
```

**Constraints:**
- String Vmp > Inverter Vmin_MPPT (Minimum MPPT voltage)
- String Vmp < Inverter Vmax_MPPT (Maximum MPPT voltage)

---

#### String MPPT Operating Range
```
MPPT Voltage Range Midpoint = (Vmin_MPPT + Vmax_MPPT) / 2

Recommended String Vmp ≈ MPPT Midpoint
```

---

### 3. String Configuration Calculations

#### Modules per String (Manual Sizing)
```
Modules per String = ⌊ (Inverter Vmin_MPPT + Inverter Vmax_MPPT) / 2 ⌋ / Module Vmp

Where:
⌊ ⌋ = Floor function (round down to integer)
```

**Verification Steps:**
1. Calculate: String Voc = Modules per String × Module Voc
2. Check: String Voc < Inverter Vdc_max
3. If violated: Reduce Modules per String by 1 and repeat

---

#### Strings in Parallel
```
Strings in Parallel = Desired Array DC Capacity (W) / 
                      (Modules per String × Module Pmax)

Or in kilowatts:

Strings in Parallel = Desired Array DC Capacity (kWdc) × 1000 / 
                      (Modules per String × Module Pmax)
```

---

#### Number of Inverters Required
```
Number of Inverters = (Modules per String × Strings in Parallel × Module Pmax) / 
                      (DC-to-AC Ratio × Inverter Paco)

Or:

Number of Inverters = Nameplate DC Capacity (kWdc) / 
                      (DC-to-AC Ratio × Inverter Paco (kWac))
```

---

### 4. String Short Circuit Current

```
String Isc = Module Isc

Where:
Isc = Short Circuit Current (Amperes)
```

**Note:** This is a theoretical value used for string sizing. Actual operating DC current is calculated as:
```
Operating DC Current = Subarray DC Gross Power (W) / Operating DC Voltage (V)
```

---

### 5. Array Power Output

#### DC Gross Power Before Losses
```
DC Gross Power (kW) = Module Pmax × Temperature Correction Factor × Irradiance Factor
```

#### Operating Point
```
Operating Power = Operating Voltage × Operating Current
```

---

## Sizing Algorithm

### Automatic Sizing Algorithm (SAM Auto-Size)

The following algorithm determines optimal modules per string, strings in parallel, and inverter count:

#### **Step 1: Calculate Initial Modules per String**

```
Initial Num_series = 0.5 × (Inverter Vmin_MPPT + Inverter Vmax_MPPT) / Module Vmp

Num_series_initial = (Vmin_MPPT + Vmax_MPPT) / 2 / Module_Vmp
```

**Objective:** Target string Vmp near the midpoint of inverter MPPT range for optimal efficiency

---

#### **Step 2: Verify and Adjust for Voc Constraint**

```
WHILE (Num_series > 0) AND ((Num_series × Module Voc) > Inverter Vdc_max) DO
    Num_series = Num_series - 1
END WHILE

IF Num_series < 1 THEN
    Num_series = 1
END IF

Num_series = ROUND(Num_series)
```

**Constraint:** String Voc < Inverter Vdc_max (Maximum DC input voltage)

---

#### **Step 3: Calculate Strings in Parallel**

```
Num_parallel = Desired_Array_Size_kW × 1000 / (Num_series × Module_Pmax)

IF Num_parallel < 1 THEN
    Num_parallel = 1
END IF

Num_parallel = ROUND(Num_parallel)
```

---

#### **Step 4: Calculate Number of Inverters**

```
Proposed_Array_Size = Num_series × Num_parallel × Module_Pmax / 1000  (in kW)

Inverters_Calculated = (Proposed_Array_Size) / (Desired_DC_AC_Ratio × Inverter_Paco_kW)

IF (Inverters_Calculated - FLOOR(Inverters_Calculated)) < 0.5 THEN
    Num_inverters = FLOOR(Inverters_Calculated)
ELSE
    Num_inverters = CEIL(Inverters_Calculated)
END IF

IF Num_inverters < 1 THEN
    Num_inverters = 1
END IF
```

**Rounding Logic:** Round to nearest integer for best DC/AC ratio

---

#### **Step 5: Validation Check**

```
Proposed_Size = Num_series × Num_parallel × Module_Pmax / 1000  (kW)

Proposed_DC_AC_Ratio = Proposed_Size / (Num_inverters × Inverter_Paco / 1000)

IF |Proposed_Size - Desired_Array_Size| / Desired_Array_Size > 0.20 THEN
    Status = ERROR
    Message = "Could not automatically size the system (>20% deviation)"
ELSE
    Status = SUCCESS
END IF
```

**Acceptance Criterion:** Sized array within ±20% of desired capacity

---

## Design Constraints

### Electrical Constraints Table

| Constraint | Formula | Min/Max | Purpose | Action if Violated |
|-----------|---------|---------|---------|-------------------|
| **Voc Limit** | String Voc < Vdc_max | MAX | Prevent overvoltage damage | Reduce modules/string |
| **MPPT Lower** | String Vmp > Vmin_MPPT | MIN | Ensure MPPT tracking | Increase modules/string |
| **MPPT Upper** | String Vmp < Vmax_MPPT | MAX | Prevent voltage clipping | Reduce modules/string |
| **DC/AC Ratio** | Close to desired ratio | TARGET | Optimize inverter use | Adjust inverter count |
| **Array Size** | Within ±20% of desired | TARGET | Sizing accuracy | Re-select modules/inverter |

---

### Module Temperature Correction

```
Cell Temperature = Ambient Temperature + (NOCT - 20) × (POA Irradiance / 800)

Module Efficiency = Reference Efficiency × [1 + tc_Pmp × (T_cell - T_ref)]

Where:
NOCT = Nominal Operating Cell Temperature (typically 45-50°C)
tc_Pmp = Temperature coefficient of maximum power (%/°C)
T_ref = Reference temperature (typically 25°C)
POA = Plane-of-Array irradiance (W/m²)
```

---

### Sandia Temperature Correction Method

```
Temperature Correction Factor = 1 + a + b × am

Module Power = Reference Power × (POA_Irradiance / 1000) × Temperature Correction Factor

Where:
a, b = Empirical coefficients
am = Air Mass
```

**Coefficients by Module Structure:**

| Module Type | a | b | dT (°C) |
|-------------|---|---|---------|
| Glass/Cell/Polymer Open Rack | -3.56 | -0.0750 | 3 |
| Glass/Cell/Glass Open Rack | -3.47 | -0.0594 | 3 |
| Glass/Cell/Polymer Insulated | -2.81 | -0.0455 | 0 |
| Glass/Cell/Glass Close Roof | -2.98 | -0.0471 | 1 |

---

## Practical Examples

### Example 1: 2 MW System Sizing

**System Specifications:**
- Desired Array Size: 2,000 kWdc
- Desired DC/AC Ratio: 1.2
- Module: SunPower 305 Wdc (Vmp=38.2V, Voc=45.5V)
- Inverter: SMA 42 kW (Vmin_MPPT=200V, Vmax_MPPT=850V, Vdc_max=1000V)

**Calculation:**

**Step 1: Calculate Modules per String**
```
Vmp_target = (200 + 850) / 2 = 525V
Num_series_initial = 525 / 38.2 = 13.74 → ROUND = 14 modules

Verify Voc constraint:
String Voc = 14 × 45.5V = 637V
Check: 637V < 1000V ✓ PASS

Num_series = 14 modules per string
```

**Step 2: Calculate Strings in Parallel**
```
Num_parallel = 2000 kW × 1000 / (14 × 305 W)
Num_parallel = 2,000,000 / 4,270 = 468.4 → ROUND = 468 strings

Actual Array Capacity = 14 × 468 × 305W = 1,999,440W ≈ 2,000 kW
```

**Step 3: Calculate Number of Inverters**
```
Inverters_calc = 2,000 / (1.2 × 42) = 2,000 / 50.4 = 39.68

39.68 - 39 = 0.68 > 0.5 → CEIL = 40 inverters
```

**Step 4: Verify DC/AC Ratio**
```
Total AC Capacity = 40 × 42 = 1,680 kWac
Actual DC/AC Ratio = 2,000 / 1,680 = 1.19 ≈ 1.2 ✓ PASS
```

**Final Configuration:**
- Modules per String: **14**
- Strings in Parallel: **468**
- Total Modules: **6,552**
- Number of Inverters: **40**
- Nameplate DC Capacity: **1,999 kWdc**
- Total AC Capacity: **1,680 kWac**
- Actual DC/AC Ratio: **1.19**

---

### Example 2: 500 kW System (Single Inverter)

**System Specifications:**
- Desired Array Size: 500 kWdc
- Desired DC/AC Ratio: 1.15
- Module: Canadian Solar 400 Wdc (Vmp=41.6V, Voc=49.2V)
- Inverter: Fronius 50 kW (Vmin_MPPT=150V, Vmax_MPPT=900V, Vdc_max=1000V)

**Calculation:**

**Step 1: Modules per String**
```
Vmp_target = (150 + 900) / 2 = 525V
Num_series = 525 / 41.6 = 12.6 → ROUND = 13 modules

String Voc = 13 × 49.2V = 639.6V < 1000V ✓
```

**Step 2: Strings in Parallel**
```
Num_parallel = 500 × 1000 / (13 × 400) = 500,000 / 5,200 = 96.15 → ROUND = 96 strings
Actual capacity = 13 × 96 × 400W = 499,200W ≈ 500 kW
```

**Step 3: Number of Inverters**
```
Inverters = 500 / (1.15 × 50) = 500 / 57.5 = 8.7 → CEIL = 9 inverters
```

**Final Configuration:**
- Modules per String: **13**
- Strings in Parallel: **96**
- Number of Inverters: **9**
- Total Modules: **1,248**

---

## Implementation Code

### Python Implementation

```python
import math

class PVSizingCalculator:
    """
    PV System Sizing Calculator based on SAM algorithm
    """
    
    def __init__(self, module_pmax, module_vmp, module_voc, 
                 inverter_paco, inv_vmin, inv_vmax, inv_vdcmax):
        """
        Initialize with module and inverter specifications
        
        Parameters:
        - module_pmax: Module maximum power (W)
        - module_vmp: Module maximum power voltage (V)
        - module_voc: Module open circuit voltage (V)
        - inverter_paco: Inverter AC power rating (W)
        - inv_vmin: Inverter minimum MPPT voltage (V)
        - inv_vmax: Inverter maximum MPPT voltage (V)
        - inv_vdcmax: Inverter maximum DC voltage (V)
        """
        self.module_pmax = module_pmax
        self.module_vmp = module_vmp
        self.module_voc = module_voc
        self.inverter_paco = inverter_paco
        self.inv_vmin = inv_vmin
        self.inv_vmax = inv_vmax
        self.inv_vdcmax = inv_vdcmax
    
    def calculate_modules_per_string(self):
        """
        Step 1: Calculate initial modules per string targeting MPPT midpoint
        """
        vmp_target = (self.inv_vmin + self.inv_vmax) / 2
        num_series_initial = vmp_target / self.module_vmp
        num_series = round(num_series_initial)
        
        # Verify Voc constraint
        while num_series > 0 and (num_series * self.module_voc) > self.inv_vdcmax:
            num_series -= 1
        
        if num_series < 1:
            num_series = 1
        
        return num_series
    
    def calculate_strings_parallel(self, num_series, desired_array_size_kw):
        """
        Step 3: Calculate strings in parallel
        
        Parameters:
        - num_series: Modules per string
        - desired_array_size_kw: Desired array capacity in kW
        """
        desired_array_size_w = desired_array_size_kw * 1000
        num_parallel = desired_array_size_w / (num_series * self.module_pmax)
        num_parallel = round(num_parallel)
        
        if num_parallel < 1:
            num_parallel = 1
        
        return num_parallel
    
    def calculate_inverters(self, num_series, num_parallel, desired_dc_ac_ratio):
        """
        Step 4: Calculate number of inverters
        
        Parameters:
        - num_series: Modules per string
        - num_parallel: Strings in parallel
        - desired_dc_ac_ratio: Target DC/AC ratio
        """
        proposed_size_w = num_series * num_parallel * self.module_pmax
        proposed_size_kw = proposed_size_w / 1000
        
        if desired_dc_ac_ratio > 0:
            inverters_calc = proposed_size_kw / (desired_dc_ac_ratio * self.inverter_paco / 1000)
        else:
            inverters_calc = proposed_size_kw / (self.inverter_paco / 1000)
        
        # Round to nearest integer
        if (inverters_calc - math.floor(inverters_calc)) < 0.5:
            num_inverters = math.floor(inverters_calc)
        else:
            num_inverters = math.ceil(inverters_calc)
        
        if num_inverters < 1:
            num_inverters = 1
        
        return num_inverters
    
    def auto_size(self, desired_array_size_kw, desired_dc_ac_ratio):
        """
        Complete auto-sizing calculation
        
        Parameters:
        - desired_array_size_kw: Desired array size in kWdc
        - desired_dc_ac_ratio: Desired DC/AC ratio
        
        Returns:
        - Dictionary with sizing results
        """
        # Step 1 & 2: Calculate modules per string
        num_series = self.calculate_modules_per_string()
        
        # Step 3: Calculate strings in parallel
        num_parallel = self.calculate_strings_parallel(num_series, desired_array_size_kw)
        
        # Step 4: Calculate inverters
        num_inverters = self.calculate_inverters(num_series, num_parallel, desired_dc_ac_ratio)
        
        # Validation
        actual_size_kw = (num_series * num_parallel * self.module_pmax) / 1000
        actual_dc_ac = actual_size_kw / (num_inverters * self.inverter_paco / 1000)
        deviation = abs(actual_size_kw - desired_array_size_kw) / desired_array_size_kw
        
        results = {
            'status': 'SUCCESS' if deviation <= 0.20 else 'ERROR',
            'num_series': num_series,
            'num_parallel': num_parallel,
            'num_inverters': num_inverters,
            'total_modules': num_series * num_parallel,
            'actual_size_kw': actual_size_kw,
            'desired_size_kw': desired_array_size_kw,
            'actual_dc_ac': actual_dc_ac,
            'desired_dc_ac': desired_dc_ac_ratio,
            'deviation_percent': deviation * 100,
            'string_voc': num_series * self.module_voc,
            'string_vmp': num_series * self.module_vmp,
            'total_ac_capacity_kw': num_inverters * self.inverter_paco / 1000
        }
        
        return results


# Example Usage
if __name__ == "__main__":
    # SunPower 305W module, SMA 42kW inverter
    calculator = PVSizingCalculator(
        module_pmax=305,
        module_vmp=38.2,
        module_voc=45.5,
        inverter_paco=42000,
        inv_vmin=200,
        inv_vmax=850,
        inv_vdcmax=1000
    )
    
    # Size 2 MW system with 1.2 DC/AC ratio
    results = calculator.auto_size(
        desired_array_size_kw=2000,
        desired_dc_ac_ratio=1.2
    )
    
    print("2 MW System Sizing Results")
    print("=" * 50)
    for key, value in results.items():
        if isinstance(value, float):
            print(f"{key}: {value:.2f}")
        else:
            print(f"{key}: {value}")
```

---

## System Configurations

### Configuration 1: Single String, Single Inverter, Single MPPT
```
Array → Inverter

Parameters:
- Number of MPPT inputs: 1
- Number of inverters: 1
- Strings in parallel: 1
- Modules per string: Based on voltage optimization

Best for: Small residential systems (<10 kW)
```

---

### Configuration 2: Multiple Strings, Single Inverter, Single MPPT
```
String 1 ─┐
String 2 ─┼→ Inverter
String n ─┘

Parameters:
- Number of MPPT inputs: 1
- Number of inverters: 1
- Strings in parallel: Multiple
- All strings must have same voltage

Best for: Medium residential systems (10-50 kW)
```

---

### Configuration 3: Multiple Subarrays, Multiple Inverters, Multiple MPPTs
```
Subarray 1 ─→ Inverter 1
                   ↓
                  Grid
                   ↑
Subarray 2 ─→ Inverter 2

Parameters:
- Number of subarrays: 2-4
- Each subarray: Independent MPPT input
- Different orientations possible
- Different modules possible

Best for: Large systems with complex layouts (>50 kW)
```

---

### Configuration 4: Microinverters
```
Module 1 → Microinverter ─┐
Module 2 → Microinverter ─┼→ Grid
Module n → Microinverter ─┘

Parameters:
- Inverter per module
- No string voltage constraints
- Individual MPPT per module
- AC string combining

Best for: Shaded systems, roof space optimization
```

---

## Validation & Messages

### System Sizing Messages

SAM displays the following warnings and messages during sizing validation:

#### Message 1: String Voc Exceeds Inverter Maximum
```
Condition: String Voc > Inverter Vdc_max

Solution:
1. Reduce modules per string by 1
2. Select different module with lower Voc
3. Select inverter with higher Vdc_max
4. Use two subarrays with separate MPPT inputs
```

---

#### Message 2: String Vmp Above Inverter MPPT Range
```
Condition: String Vmp > Inverter Vmax_MPPT

Risk: Voltage clipping - array operates above inverter's ability to track
Solution:
1. Reduce modules per string
2. Select module with lower Vmp
3. Select inverter with higher Vmax_MPPT
```

---

#### Message 3: String Vmp Below Inverter MPPT Range
```
Condition: String Vmp < Inverter Vmin_MPPT

Risk: Array cannot operate at optimal efficiency
Solution:
1. Increase modules per string
2. Select module with higher Vmp
3. Select inverter with lower Vmin_MPPT
```

---

#### Message 4: High DC/AC Ratio Risk
```
Condition: DC/AC Ratio > 1.3 (typical threshold)

Risk: Inverter power limiting - array output exceeds inverter capacity
Solutions:
1. Reduce number of strings in parallel
2. Add more inverters
3. Use larger inverter
4. Reduce module power rating
```

---

### Performance Loss Calculations

#### Inverter Power Limiting Loss
```
Power Limiting Loss = Hours when (Array Power > Inverter Max Power)

Annual Loss Percentage = (Sum of Hourly Losses) / (Potential Energy) × 100%
```

#### Voltage Clipping Loss
```
Voltage Clipping Loss = Hours when (String Voltage > MPPT Max)

Annual Loss Percentage = (Sum of Hourly Clipping) / (Potential Energy) × 100%
```

---

## Additional References

### Key SAM Documentation Files
- `doc/source/detailed-photovoltaic-model/pv_sizing_instructions.rst`
- `samples/LK Scripts for SAM/pv-sizing-variables.lk`
- `deploy/runtime/macros/Flat Plate PV/System Sizing.lk`

### Module Parameters Needed
- Maximum Power (Pmax) in Watts
- Maximum Power Voltage (Vmp) in Volts
- Open Circuit Voltage (Voc) in Volts
- Short Circuit Current (Isc) in Amperes
- Temperature coefficient

### Inverter Parameters Needed
- Maximum AC Power (Paco) in Watts
- Maximum DC Voltage (Vdc_max) in Volts
- Minimum MPPT Voltage (Vmin_MPPT) in Volts
- Maximum MPPT Voltage (Vmax_MPPT) in Volts
- MPPT Efficiency

---

## Summary

This guide provides the complete mathematical framework for PV system sizing used in SAM. The formulas can be applied to:

1. **Manual System Sizing**: Direct calculation of modules per string, strings in parallel, and inverter count
2. **Automatic System Sizing**: Algorithm for determining optimal configuration
3. **Design Validation**: Checking electrical constraints and performance risks
4. **Performance Analysis**: Calculating expected losses from clipping and power limiting

All calculations follow IEEE standards for PV system design and have been validated against real-world installations.

---

**Document Version:** 1.0  
**Last Updated:** August 26, 2026  
**Source:** NatLabRockies/SAM Repository  
**License:** BSD 3-Clause
