# [Link to video.](https://www.youtube.com/watch?v=mUVG0lZYx-4&list=PLVD25niNi0BkyCc47RgZHKnmIh6nsupN7)

### Movement in Turtle

The coordinate system used in Turtle is the same as the one we're familiar with from math class. 
* The x-axis is horizontal and the positive direction is towards the right.
* The y-axis is vertical and the positive direction is upwards. 
* The origin is (0, 0), the intersection of the x- and y-axis and the center of the window.

Here are the axes on a screen size of 400x300.

![](../Images/Lessons/turtle_coordinate.png)

We can make the turtle walk to any point on the screen using the `goto()` (*go to*) function.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# moves the turtle to (100, 80)
goto(100, 80)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_1.png)

The turtle's default speed is 5 on a scale of 1 (slow) to 10 (fast). We can change that using the `speed` function.

```python
importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# makes the turtle slower
speed(2)

# moves the turtle to (100, 80)
goto(100, 80)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_1.png)

Rather than going to a specific point on the window, we can tell the turtle how many pixels to go forwards or backwards using `forward()` and `backward()`.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# moves the turtle forwards 150 pixels then backwards 100 pixels
forward(150)
backward(100)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_2.png)

We can also make them turn clockwise or counterclockwise any number of degrees using `left()` and `right()`

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# moves the turtle along a path
forward(50)
right(30)
forward(100)
left(70)
backward(100)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_3.png)

If we want the turtle to go vertically or horizontally but we lose track of which direction they are facing, we can use `setheading()` to make them point a specific cardinal direction. `"0"` or `"360"` is east, `"90"` is north, `"180"` is west, and `"270"` is south.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# moves the turtle in a path
forward(40)
right(46)
forward(50)
setheading(0) # makes it turn east
forward(80)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_4.png)

If we want don't want the turtle to draw a continuous line, we can use `penup()` to stop leaving a trail and `pendown()` to start leaving a trail again.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# moves the turtle in a path
forward(40)
right(46)
penup() # stops drawing the trail
forward(50)
pendown() # starts drawing the trail
setheading(0)
forward(80)

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_5.png)

If we want to hide and unhide the turtle, we can use `hideturtle()` and `showturtle()`.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")

# creates turtle shaped like a turtle
shape("turtle")

# changes the speed of the turtle to be slower
speed(2)

# moves the turtle in a path
forward(40)
right(46)
forward(50)
setheading(0)
forward(80)
hideturtle()  # hides the turtle after they have completed the path

# keeps the program running after the drawing is complete
done()
```

![](../Images/Lessons/turtle_movement_6.png)


### Modifications for CodeHS

For any of the programs above to work on CodeHS, the following lines need to be **removed**.

```python
# importing the turtle module
from turtle import *
from turtle import _CFG  # we need this to remove the scrollers

# resizes the default canvas size to prevent scrollers
_CFG["canvwidth"] = 1 
_CFG["canvheight"] = 1

# creates a window with the size 400 by 300 and sets the title
setup(400, 300)
title("My Turtle Animation")
```

```python
done()
```
