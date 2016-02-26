# line()

| Table Of Contents  |
| :-------------: |
| 1. [Syntax](#syntax)|
| 2. [Usage](#usage)|
| 3. [Headache section](#headache-section-aka-technical-stuff)|
| 4. [See Also](#see-also)|
## Syntax


``lineFACING(lenght, x-coordinate, y-coordinate, red-ammount, green-ammount, blue-ammount, clip, thickness)``

| Example name  | In-Engine variable | Meaning  | Accepted values |
| ------------- |:-------------:     | :-----:  | --------------- |
| FACING        | n/a                | Which direction does line grow    | Up,Down,Left and Right                |
| x-coordinate  | int x                  |   Start point for the line    | 0-800                |
| y-coordinate  | int y                  |   Another star point for the line    | 0-600    |
| red-ammount   | int r                  | Ammount of red color in line | 0-255|
| green-ammount | int g                  | Ammount of green color in line | 0-255|
| blue-ammount   | int b                  | Ammount of blue color in line | 0-255|
| clip          | static bool clip       | Will line drawer check for window boundaries | boolean value |
| thickness     | int thick          | Thickness of the line or size of second rectangles face | n/a|

## Usage

Line() function is partly out-dated name for this function becase if you crank up thickness enough, you get rectangle. So if lenght is shorter than thickness, it will became rectangle. Got it? Good. 

When you want to draw rectangle using line() function you need to first think how long you want the rectangle to be and where does it start. In this example we start from coordinates 400x400 (so x is 400 and y is 400) and want the line to be 200 pixels long. I choose facing ``right`` so lenght will be added to right side from start point. I want to make line red so lets set ``r`` to 255 and leave ``g`` and ``b`` 0. We don't really need clip becase the line will not move anywhere nor is going over window boundaries, so ``clip`` is ``false``. Lastly we set thickness. I want to make square so lets set ``thick`` to 200 which is same as ``lenght`` or ``l``. So we get following syntax:

``lineRight(200,400,400,255,0,0,false,200);``

This will draw following to screen:

![example1](http://puu.sh/nl44W/a257aba923.png)

## Headache Section (aka technical stuff)

If clip boolean is true, line() will check from the origin spot if the rectangle will fit in to place. If not will move it so it fits. 

## See Also
- For entity line() check [line entity](https://github.com/TheKooxd/KoiEngine/wiki/line entity)