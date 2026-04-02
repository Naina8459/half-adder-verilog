# Half Adder Verilog

This repository contains a full implementation of a half adder in Verilog. A half adder is a digital circuit that computes the addition of two bits. It has two outputs: the sum and the carry.

## Table of Contents
1. [Introduction](#introduction)
2. [Module Description](#module-description)
3. [Examples](#examples)
4. [Usage](#usage)
5. [License](#license)

## Introduction
A half adder is a simple digital logic circuit that performs the addition of two single binary digits. It provides two outputs: 
- **Sum (S)**: The sum output, which is the result of the addition without considering the carry.
- **Carry (C)**: The carry output which is used when the sum exceeds the value that can be represented with the available number of bits.

## Module Description
The half adder can be defined in Verilog as follows:

```verilog
module half_adder(
    input A,
    input B,
    output sum,
    output carry
);
    assign sum = A ^ B;    // XOR gate for sum
    assign carry = A & B;  // AND gate for carry
endmodule
