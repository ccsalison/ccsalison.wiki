* **Purpose of DFT**: to place "hardware hooks" on die to enable quality-reliability measurement
* quality goals met
* meet cost-of-test goals
* enable some form of test vesctor automation ie. automatic test pattern generation (ATPG)

## Defect
* Physical problem occur in silicon (can be in diff groupings)
* Common silicon CMOS defects: gate-oxide shorts, insufficient doping, process or mask errors, metal trace opens, metal trace bridges (resistive and 0 ohm), open and plugged vias (anomalies in the vertical interconnections between metal layers), shorts to Power (Vdd) or Ground (Vss) 

## Fault
* model of the failure mode of the defect that relates the defect to circuit behavior
* Single-stuck-at-fault: shorts or opens in G2D or S2SB (source to substrate)
* Delay fault: small metal open on a connection trace, logic value propagates but by tunneling current, hence slowed
* undetected, blocked, tied, redundant, or untestable

## Failure
* defect != failure; fault != failure
* 2 criteria:
> 1. The fault model is exercisable and observable.
> 2. Failure measurement criteria is established. 
* **Faults that are NOT failures**
