# Instructions
This assignment will require you write and submit several `python` files. Make sure you read the instructions carefully in order to not miss any of them. **Each one of your programs should have at least one function that you have defined. Don't forget to CALL the function after you have defined it.**


## Program 1: Trains, Coal, and Water🚂🔥💧 
A particular steam locomotive consumes 1 ton of coal per every twelve miles and 150 gallons of water per mile. Write a program (called _steam_train.py_) that uses a loop to display both the amount of coal (in pounds) and water (in gallons) over the course of 50 miles. Start at 0 miles and increment by 5 miles each iteration. 

👀 _Hint: Use the third argument in the `range` function found in the loop header to set up the 5-mile increments._

## Program 2: Temperature Converter 🌡️🔥❄️ 
Write a program (called temperature_table.py) that displays a table of the Celsius temperatures from -50 -- 50 degrees, their Fahrenheit equivalents, and their Kelvin equivalents. Use string formatting (`f-string`) to make the output as neat and tabular as you can. **You must use a loop to generate these values**.

The following table contains the conversion formula for Celsius to Fahrenheit and Kelvin.

Unit | Converted To | Formula
--- | --- | ---
Celsius | Fahrenheit | $F=9/5C+32$
Celsius | Kelvin | $K=C+273.15$

The following screenshot is an example of what your output could look like.

<p align = "center">
<img src="https://github.com/user-attachments/assets/8541688b-7ba0-4e4e-8078-7235affeeb61">
</p>

👀 _Hint: use your loop control variable to track the Celsius temperatures. Inside the loop, perform the conversions and output of each "row" of your tabular output._

## Program 3: Birth Constellation ⭐♏ 
Use graph paper or an online plotting tool to obtain the coordinates of each star in your birth constellation (to your best approximation).

I used [this tool](https://oercommons.s3.amazonaws.com/media/courseware/relatedresource/file/imth-6-1-9-6-1-coordinate_plane_plotter/index.html) in the screenshot below -- the coordinates in a plane are provided, which will make the program easier to write.

<p width="150px" align="center">
<img src="https://github.com/user-attachments/assets/9408154c-5dcf-43b7-be64-1a3f01b0c1ff">
</p>

Write a program (called _constellation.py_). **In a multi-line comment, write out each of the coordinates you will need to use.** In this program, use the `turtle` module to plot out the constellation, drawing the stars with the `dot` function, and the lines with the `goto` function. The screenshot below shows the output I generated for my constellation (Scorpio). Remember to consult the Python docs for the `turtle` documentation if needed.

<p align="center">
<img src="https://github.com/user-attachments/assets/f6c822b2-d97f-40df-9d94-fada71ae8c24">
</p>

👀 _Hint: You may need to scale your coordinates to fit the `turtle` window better. Remember `penup` and `pendown` will allow you to show/hide the lines as the `turtle` moves as needed. Your drawing may not be 100% accurate to the constellation, but try your best!_

# Submission
Submit the following Python files to the DropBox on D2L by the specified due date.
* _bone_collector.py_
* _steam_train.py_
* _temperature_table.py_
* _constellation.py_

