This program contains utilities used to work with slope fields.

Program Name: `SLOPEFLD`

# Table of Contents
- [How to Run](#how-to-run)
- [Generating a Slope Field](#generating-a-slope-field)
  - [Inputting the Derivative](#inputting-the-derivative)
  - [Run](#run)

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

Press the `y=` button on your calculator and input the derivative into the Y1 slot. To input Y, press `alpha+4`. For the example, we will be using the derivative dy/dx = 2x+y.

![Capture1-1620920008667](https://user-images.githubusercontent.com/47395245/118148939-0c472480-b3df-11eb-8d96-419a876a285b.png)

## Run
Run the program using the steps shown in [How to Run](#how-to-run). Then, select menu option 1 (Generate Slope Field). You should see the screen shown below.

![Capture2-1620920279327](https://user-images.githubusercontent.com/47395245/118149587-ad35df80-b3df-11eb-9bc2-432ab3a5d2fa.png)

Input the bounds of X and Y. This controls the size of the graph. Type in the values when prompted. For this example, we will be using an x interval of [-3,3] and a y interval of [-2,2] for a total graph size of 7 by 5.

![Capture3-1620920406916](https://user-images.githubusercontent.com/47395245/118149872-f9811f80-b3df-11eb-82f2-ac02d5c26fc9.png)

After you finish typing the values, press `enter`. The calculator will generate a slope field and display it on the screen. To exit the program, press the `clear` button on your calculator.

![Capture4-1620920562391](https://user-images.githubusercontent.com/47395245/118150245-567cd580-b3e0-11eb-9769-dac847a76076.png)

You can access a matrix of the slope values by pressing `2nd+x^-1` on your calculator and selecting `[A]`.

![Capture6-1620920724955](https://user-images.githubusercontent.com/47395245/118150585-b70c1280-b3e0-11eb-8009-7dedb05b36bd.png)

If you encounter errors when running this, see [recovering from errors](#recovering-from-errors) to recover your graph settings and y= equations. If you encounter a divide by 0 error, see [variable ignores](#variable-ignores) for how to avoid this error in the future. To see the slope field again, see [recalling a slope field](#recall-slope-field).