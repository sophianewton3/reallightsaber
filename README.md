# - Background: black
# - Hilt: silver/gray with a darker grip
# - Blade: draws white first, then animates to purple

import turtle
import time

# SETUP (screen + turtle)
screen = turtle.Screen()
screen.bgcolor("black")
screen.title("Purple Lightsaber")

pen = turtle.Turtle()
pen.speed(0)          # fast drawing
pen.hideturtle()      # hide turtle arrow
pen.pensize(10)

def draw_segment(color, length):
    pen.pencolor(color)
    pen.forward(length)


# MOVE to start position (MOVEMENT)
pen.penup()
pen.goto(-150, -120)
pen.setheading(0)     # point right
pen.pendown()

# DRAW HILT (shapes + color)

pen.pensize(18)
draw_segment("#C0C0C0", 120)   # silver hilt body

# Add a darker grip section
pen.pensize(16)
pen.penup()
pen.goto(-100, -120)
pen.pendown()
draw_segment("#404040", 55)    # grip

# Add small ring details ...lines
pen.pensize(18)
pen.penup()
pen.goto(-70, -120)
pen.pendown()
draw_segment("#A9A9A9", 8)

pen.penup()
pen.goto(-40, -120)
pen.pendown()
draw_segment("#A9A9A9", 8)

# MOVE to blade start 
pen.penup()
pen.goto(-30, -120)
pen.setheading(60)    # angle blade upward-right
pen.pendown()

# DRAW BLADE WHITE FIRST (ITERATION)
pen.pensize(12)
blade_piece = 8
blade_pieces_total = 22  # bigger number = longer blade

pen.pencolor("white")

# ITERATION (loop) to build the blade
for i in range(blade_pieces_total):
    pen.forward(blade_piece)

# ANIMATE COLOR CHANGE: white -> purple
# using a list of colors (simple list + loop).

# Back to blade start
pen.penup()
pen.goto(-30, -120)
pen.setheading(60)
pen.pendown()

# A simple color list from light to purple
colors = [
    "#FFFFFF", "#F7E8FF", "#EFCBFF", "#E3A8FF",
    "#D27BFF", "#C24DFF", "#B000FF", "#8A00D4"
]

# ITERATION again (loop through colors)
for c in colors:
    # go back to start each time so we repaint over the blade
    pen.penup()
    pen.goto(-30, -120)
    pen.setheading(60)
    pen.pendown()

    pen.pensize(12)
    pen.pencolor(c)

    # draw the same blade again, segment by segment
    for j in range(blade_pieces_total):
        pen.forward(blade_piece)

    time.sleep(0.08)  # small pause so you can see it change

# CONDITIONAL (if statement)
if c == colors[-1]:
    pen.penup()
    pen.goto(-140, 140)
    pen.pencolor("white")
    pen.write("NEVER TELL ME THE ODDS", font=("Arial", 20, "bold"))

turtle.done()
