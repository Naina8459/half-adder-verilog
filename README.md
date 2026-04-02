Half Adder in Verilog

A digital logic implementation of a half adder circuit using Verilog HDL.

Overview

A half adder is a basic combinational logic circuit that adds two single-bit binary numbers and produces a sum and carry output.

Inputs

a: First input bit
b: Second input bit
Outputs

sum: Sum of the two input bits (a XOR b)
carry: Carry output (a AND b)
Circuit Components

XOR Gate: Used to calculate the sum bit
AND Gate: Used to calculate the carry bit
How It Works

verilog
module half_adder(input a, b, output sum, carry);
xor x1(sum, a, b); // XOR gate for sum
and a1(carry, a, b); // AND gate for carry
endmodule

The circuit uses:

XOR operation: sum = a XOR b
AND operation: carry = a AND b
Files in This Repository

half_adder.v - Verilog module for the half adder
half_adder schematic.png - Circuit diagram
half_adder timing diagram.png - Timing waveforms
README.md - This file
Usage

You can use this half adder module in your Verilog projects by instantiating it:

verilog
wire sum_out, carry_out;
half_adder my_adder(.a(input_a), .b(input_b), .sum(sum_out), .carry(carry_out));

Author

Created by Naina8459 (Rushi Awhale)

Applications

Building blocks for full adders
Multi-bit adders
Arithmetic logic units (ALU)
Digital calculators
