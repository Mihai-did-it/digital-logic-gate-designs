# README

# Digital Logic Gate Designs

This project contains a collection of simple digital logic circuit designs represented both as Boolean equations and Logisim `.dig` circuit files. Each part demonstrates a different logic function built from AND, OR, and NOT gates.

--------------------------------------------------------------------------------

## Overview

The designs correspond to small combinational logic circuits with three binary inputs (in0, in1, in2) and a single output (out_0).  
Each circuit is defined by a Boolean expression and implemented visually in Logisim for simulation.

--------------------------------------------------------------------------------

## Files

| File | Description |
|------|--------------|
| part_a.dig / part_a.txt | Circuit A implementing `out_0 = (in0 ∧ ¬in1) ∨ in2` |
| part_b.dig / part_b.txt | Circuit B implementing `out_0 = ¬in0 ∨ ¬in1 ∨ ¬in2` |
| part_c.dig / part_c.txt | Circuit C implementing `out_0 = (in0 ∧ in2) ∨ (in0 ∧ in1)` |

Each `.txt` file defines the Boolean equation for its corresponding `.dig` schematic, allowing clear reference between symbolic and graphical designs.

--------------------------------------------------------------------------------

## Logic Details

### Part A
**Equation:**  
out_0 = (in0 ∧ ¬in1) ∨ in2  

**Description:**  
Outputs true when in0 is true and in1 is false, or when in2 is true.  
This circuit demonstrates use of a NOT gate in combination with AND and OR.

---

### Part B
**Equation:**  
out_0 = ¬in0 ∨ ¬in1 ∨ ¬in2  

**Description:**  
Outputs true unless all inputs are 1.  
Equivalent to the NOR of inputs negated, effectively representing NAND-like behavior using OR and NOT.

---

### Part C
**Equation:**  
out_0 = (in0 ∧ in2) ∨ (in0 ∧ in1)  

**Description:**  
Outputs true when in0 is high together with either in1 or in2.  
Demonstrates shared input fan-out to multiple AND gates combined via OR.

--------------------------------------------------------------------------------

## Usage

1. Open any `.dig` file in **Logisim Evolution** or **Logisim Classic**.  
2. Observe and simulate the circuit by toggling in0, in1, and in2 switches.  
3. The `out_0` LED or output pin will show the logical result.  
4. Compare the output behavior with the Boolean expressions in the `.txt` files.

--------------------------------------------------------------------------------

## Verification

Each design can be verified by creating a truth table for all input combinations:

| in0 | in1 | in2 | out_0 (A) | out_0 (B) | out_0 (C) |
|-----|-----|-----|------------|------------|------------|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 1 |

You can verify these outputs directly within Logisim or with a Boolean algebra checker.

--------------------------------------------------------------------------------

##  Context

These circuits illustrate fundamental logic gate relationships:
- Part A demonstrates **conditional logic** (AND + NOT + OR).
- Part B represents **negated OR logic**, equivalent to “not all true”.
- Part C demonstrates **multi-condition logic sharing a common variable**.

These small circuits are commonly used in introductory courses on digital systems and computer architecture.

