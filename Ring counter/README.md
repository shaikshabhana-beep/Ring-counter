# Ring Counter

## Description

A Ring Counter is a shift-register counter where a single `1` circulates continuously through the flip-flops.

## Features

* 4-bit Ring Counter
* Synchronous operation using a clock
* Active-high reset
* Simple Verilog HDL implementation

## Files

* `ring_counter.v` – Main Ring Counter design
* `ring_counter_tb.v` – Testbench for simulation
* `expected_output.txt` – Expected simulation output

## Working

When reset is applied, the counter is initialized to `0001`. On every rising edge of the clock, the `1` shifts to the next position.

Sequence:

`0001 → 0010 → 0100 → 1000 → 0001`

## Tools

* Verilog HDL
* Icarus Verilog / ModelSim / Vivado

## Applications

* Sequence generation
* Timing circuits
* Digital control systems
* Frequency division and counting circuits
