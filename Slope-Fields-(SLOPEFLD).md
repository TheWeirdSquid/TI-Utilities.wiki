This program contains utilities used to work with slope fields.

Program Name: `SLOPEFLD`

# Table of Contents
- [How to Run](#how-to-run)
- [Generating a Slope Field](#generating-a-slope-field)

# How to Run
1. Press the `prgm` button on your calculator. Navigate to `SLOPEFLD` and select it.

![Capture1-1620745097230](https://user-images.githubusercontent.com/47395245/117837877-ce63c800-b247-11eb-8214-2b089c2d3a3d.png)

2. You should see `prgmSLOPEFLD` appear on your calculator.

![Capture2-1620745178240](https://user-images.githubusercontent.com/47395245/117838057-fbb07600-b247-11eb-961c-1581090268fa.png)

3. Press `enter` to run the program.

![Capture3-1620745213227](https://user-images.githubusercontent.com/47395245/117838159-1125a000-b248-11eb-8e82-ccdec19acbb5.png)

# Generating a Slope Field
This program allows you to generate a visual slope field, as well as a matrix with each slope.

This program is limited by the amount of memory in the calculator, and division by 0 errors. Due to the fact that TI-BASIC has no error handling, if the calculator is made to divide by 0, the program will crash. This doesn't matter if the derivative used does not contain division by one of the variables (for example, 2X+Y). The program contains a workaround for this issue. If using an equation which contains division (for example, X/Y), please see [variable ignores](#variable-ignores).

## Inputting the Derivative
The program takes the derivative equation from the Y1 equation slot. This allows you to use Mathprint features when inputting the equation.