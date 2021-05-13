This program contains utilities used to work with slope fields.

Program Name: `SLOPEFLD`

# Table of Contents
- [How to Run](#how-to-run)
- [Generating a Slope Field](#generating-a-slope-field)
  - [Inputting the Derivative](#inputting-the-derivative)
  - [Run](#run)
- [Variable Ignores](#variable-ignores)
- [Recall Slope Field](#recall-slope-field)
- [Get Slope at Point](#get-slope-at-point)
- [Restore Data](#restore-data)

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

# Variable Ignores
Variable ignores allow the program to circumvent divide by 0 errors. Unfortunately, these ignores must be set manually. An ignore is an X or Y value that the calculator will not try to parse when generating the slope field. Instead, it will skip these values. In these examples, we will be using dy/dx = x/y as our derivative equation.

1. Input the derivative equation like normal (see [inputting the derivative](#inputting-the-derivative)), but also set Y2 equal to your variable ignore. The equation should be either `X=num` or `Y=num`, where `num` is the value you want the calculator to ignore. You can type `=` by pressing `2nd+math` on your calculator and selecting the `=` character. For our example, we would divide by 0 when y is 0, so we will set our ignore to `Y=0`.

![Capture15-1620922848128](https://user-images.githubusercontent.com/47395245/118154936-a742fd00-b3e5-11eb-808d-ecbae5b950cd.png)

2. Run the program normally. See [Generating a Slope Field](#generating-a-slope-field). You will see that Y=0 is skipped when generating the slope field. 

![Capture17-1620923060471](https://user-images.githubusercontent.com/47395245/118155351-27696280-b3e6-11eb-9e16-4b6161760881.png)

In the slope matrix (`[A]`), the skipped values will be left as 0.

Note: If you encounter a divide by 0 error when trying to run the program, set either Y or X to a value other than the ignore before running the program. Set Y if the ignore is Y and X if the ignore is X.

![Capture16-1620923019306](https://user-images.githubusercontent.com/47395245/118155275-0dc81b00-b3e6-11eb-890d-258debc0f3c1.png)

# Recall Slope Field

This recalls the slope field image generated by the [generate slope field](#generating-a-slope-field) function.

1. Run the program by following the steps in [How to Run](#how-to-run). Then, select menu option 2 (Recall Slope Field).

![Capture7-1620921748297](https://user-images.githubusercontent.com/47395245/118152799-1b2fd600-b3e3-11eb-8783-139ae6ec4900.png)

The last generated slope field will appear. To exit, press the `clear` button on your calculator.

![Capture8-1620921786234](https://user-images.githubusercontent.com/47395245/118152857-2e42a600-b3e3-11eb-902c-0dc6bdbb029c.png)

# Get Slope at Point

This uses the derivative stored in Y1 and calculates the slope at a single point.

1. Input the derivative into Y1. For steps, see [inputting the derivative](#inputting-the-derivative).

![Capture1-1620920008667](https://user-images.githubusercontent.com/47395245/118148939-0c472480-b3df-11eb-8d96-419a876a285b.png)

2. Run the program using the steps in [How to Run](#how-to-run). Select menu option 3 (Get Slope At Point).

![Capture9-1620922090939](https://user-images.githubusercontent.com/47395245/118153425-e4a68b00-b3e3-11eb-8df6-41a3fa19a002.png)

3. Input the X and Y values of the point. For this example, we will use the point (1,2).

![Capture10-1620922182583](https://user-images.githubusercontent.com/47395245/118153623-1ae40a80-b3e4-11eb-8c72-fdfc59853744.png)

4. When you press `enter`, the slope for that point will be displayed.

![Capture13-1620922239099](https://user-images.githubusercontent.com/47395245/118153754-3e0eba00-b3e4-11eb-93a5-6081a3a8d4ad.png)

# Restore Data
Restores your graph settings and y= equations if an error occurs when the program is running.

1. Run the program using the steps in [How to Run](#how-to-run). Select menu option 4 (Restore Data).

![Capture14-1620922391827](https://user-images.githubusercontent.com/47395245/118154052-9776e900-b3e4-11eb-8b7d-255dcbb820c7.png)

2. When you press enter, your graph settings and y= values will be restored. If you've run [generate slope field](#generating-a-slope-field) or [recall slope field](#recall-slope-field) again since your graph settings and y= values were changed, this will not work as your original values will have been overwritten by the blank values.