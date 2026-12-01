<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 2-to-1 multiplexer that uses combinational logic to select between two data inputs. The circuit has three inputs A, B, and S and one output Y. It uses two AND gates, one NOT gate, and one OR gate. When the select input S is 0, the output follows input A. When the select input S is 1, the output follows input B.

## How to test

To test the circuit, use the switches to change the values of inputs A, B, and S. Observe the LED connected to output Y. The LED should turn on when the selected input is 1 and turn off when the selected input is 0. Test all eight possible input combinations and compare the results with the multiplexer truth table to verify that the circuit works correctly.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
Three switches to control inputs A, B, and S, one LED to display output Y, and a ground connection.
