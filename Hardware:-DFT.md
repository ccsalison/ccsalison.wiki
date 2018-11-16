# Fundamentals
* **Purpose of DFT**: to place "hardware hooks" on die to enable quality-reliability measurement
* quality goals met
* meet cost-of-test goals
* enable some form of test vesctor automation ie. automatic test pattern generation (ATPG)
* Fault grading/Vector grading\
**Fault coverage = (total detected faults/ (total fault population)**

### Defect
* Physical problem occur in silicon (can be in diff groupings)
* Common silicon CMOS defects: gate-oxide shorts, insufficient doping, process or mask errors, metal trace opens, metal trace bridges (resistive and 0 ohm), open and plugged vias (anomalies in the vertical interconnections between metal layers), shorts to Power (Vdd) or Ground (Vss) 

### Fault
* model of the failure mode of the defect that relates the defect to circuit behavior
* Single-stuck-at-fault: shorts or opens in G2D or S2SB (source to substrate)
* Delay fault: small metal open on a connection trace, logic value propagates but by tunneling current, hence slowed
* undetected, blocked, tied, redundant, or untestable

### Failure
* defect != failure; fault != failure
* 2 criteria:
> 1. The fault model is exercisable and observable.
> 2. Failure measurement criteria is established. 
* **Faults that are NOT failures**
> small delay faults on paths with large timing margins
> stuck-at faults on redundant or reconvergent fanout logic
> current leakage less than an established level

## Fault modeling
* Translation of physical defects to a mathematical construct that can be replicated and understood by a software simulator for the purpose of providing a metric for quality measurement.

### DC Fault models
**Single-stuck-at fault**
* DC(static) approximation whereby all failures are represented as an individual gate-level pin port or wire net connection that acts as if it were shorted to Vdd or Vss
* Assumption: requires that only one fault exist at a time during any analysis
* applied regardless f or time domain considerations
* Will cause Boolean gate error → failure
* Observation of the voltage value representing Boolean logic

### AC Fault models
**Transition delay fault model**
* similar to DC single-stuck-at fault, applies on the slow-to-rise (0-1 transition) or the slow-to-fall (1-0 transition) transitions

**Path delay fault model**
* sum of combinational gate transition delays along an identified circuit path

### Current-based fault models
**Pseudo-stuck-at fault model**
* Iddq test (apply a state and stop the clock and measure the leakage or Iddq)
* drive the fault effect to the output of a gate and observe event by measuring current of the supply or return current being used by the device
* quiescent current measurement is effective ∵ non-switching gates can be modeled as only  using quiescent or diode reverse current-the leakage current used by a static non-switching device should be very low (the sum of the reverse currents for the number of transistors on the device), any active bridging, shorts, and some open defects should result in a current measurement that is an order-of-magnitude greater than the "quiescent current rating" (leakage)

**Toggle fault model**
* toggle model=ability to place every net, node, and gate connection to a logic 1 or 0
* no driving values to an observe point

**Quiet vector selection**
* requirement for fault models used for I measurement technique:
> design must be in static or quiet state during observation (no active I sources and sinks/pullup and pulldown logic that can compromise the detection of fault) ∵ quiescent I can be very low ≈ 10µA

## Types of testing
Test style
1. broad/parallel: functional testing
2. serial scan: structural testing
3. built-in self-test (BIST): exhaustive testing

**Functional testing**
* verify model/logic behaves as intended: logic, timing standard, power consumption
* = design verification test

**Structural testing**
* be done with reliance on the static stuck-at fault model

**Combination exhaustive and pseudo-exhaustive testing
* vectors applied without understanding of the circuit

**Full exhaustive testing**
* apply all possible combinational value to input
* may be applied for characterization purposes without understanding the circuit

## Pin Timing
* Input setup time: time the signal must arrive and be stable before the clock edge to ensure capture
* Input hold time: time the signal must remain stable after the clock edge to ensure that capture is stable
* Output **valid** time: time the signal takes to be valid (or tristated) and stable on the output after clock edge
* Output hold time: time that the signal remains available after output valid so that it can be used

# ATPG Fundamentals
Library support→Netlist conditioning→Observe point assessment→Vector generation/simulation→vector compression→vector writing

# Scan architecture and techniques

**Scan testing** is the process of using a scan architecture to conduct testing and is a structured methodology because it is standardized, repeatable, and easily automate-able. An optimized test architecture used for structural test; meanwhile, ATPG to create "high fault coverage" vectors.

**Functional test**: application of functional, operational, or behavioral vectors to a circuit under test.\
ie. Some mixed circuit with combination inputs and sequential depth (requires clocking)

**Scan effective circuit** 
* optimization for most ATPG tools that converts the sequential design description into a combination-only circuit.
* direct access to internal nodes by converting every ff to at least a pair of test points
* ATPG tools can assume sequential elements are not in the circuit, but only control and observe points exist. Simulation/rule checking was done to ensure scan load-unload occur correctly, and functional sample operation involving the now-absent ff is understood.