Welcome to the Frogger wiki!
# Project Description 
The project I chose to create is a re-make of the 1980's game Frogger. This game consists of a player-controller frog moving across several lanes with moving cars going from the left side of the screen to the right.  The goal of this game is to get the frog across the roads all the way to the pond. The player controls the frog by moving it up down left and right using the KEYS on the DE2-115 board.  Once completed a winning screen will appear, waiting for the game to be reset.  If the player comes into contact with any of the vehicles a losing screen will appear, implying you have lost the game.  
# Design Description
The design of my Frogger game mainly consisted under one Verilog file where I drew the game and created multiple always blocks to construct the functions of the game.  Some of those functions include moving the cars across the screen, "winning" and "losing" logic, and player movement logic.  These blocks have provided comments above them to help explain what each of them are used for.
## _vga_driver_to_frame_buf.v_
This Verilog file is the top-level module that includes almost all the code and logic in my game.  It starts off by instantiating many of the parameters, registers, variables, and the VGA driver to compute the "behind-the-scenes" or "background" code that the players and viewers never see or notice.  These variables are followed by the creation and motion of the vehicles moving across the roads.  These cars are controlled by a set timer that slows the car movement down by looping through and counting the clicks of the machines clock in comparison with the timer and incrementing each car's x-position every loop.  Next comes the logic for the frog's movement and starting position.  The frog uses similar logic to the cars except instead of having a set distance to move by, the frog takes in player input.  It is set to move at a similar, but slightly faster speed than the cars when the player presses the KEY's on the DE2-115 board.  Everytime the game is reset the frog is also sent back to it's initial starting position underneath the roads.  Following the frog's movement, is the winning and losing logic.  I created a simple if statement with a single bit variable that tells the game when the frog has reached the pond or has been hit by a car.  Once these variables are activated they will send a smiley face or frowny face depending on what the players outcome was.  The final portion of my code is the section that draws the image to the screen through the VGA port.  Using x and y variables I drew the background lanes, individual cars, frog, and the ending screens.  
## _vga_frame_driver_
This code manages the display of a 640x480 resolution image on a VGA monitor by using a double-buffering technique and a finite state machine to alternately read from and write to memory.  It generates necessary VGA signals such as horizontal sync (HS), vertical sync (VS), and blanking signals to connect our code to the bits on the monitor.  This module was borrowed from the "VGA_ON_DE1_SoC" project (link below).
## _vga_driver_
The VGA driver generates the necessary VGA sync signals (hsync, vsync) and manages the active pixel space for a 640x480 resolution display.  It divides the clock to produce the 25 MHz pixel clock (vga_clk) and counts pixel cordinates (xPixel and yPixel).  The module ouputs signals to indicate when the current pixel is within the active area (active_pixels) and when a full frame is completed (frame_done).  It also provides control signals for blanking and synchronization, ensuring proper display timing on a VGA monitor. This module was also borrowed from the "VGA_ON_DE1_SoC" project (linked below).
# Potential Improvements 
A few protentional improvements I could have made to this game is a higher level of difficulty / more levels and better graphic designs.  
## Difficulty
My design is a simple one level frogger game with 5 roads with one lane of cars.  The game could be made more complex by adding more lanes or roads, more obstacles, as well as having multiple levels.  A difficulty I may have run into if I chose to add difficulty is providing obstacles other than roads and cars.  In the original game some levels may have included obstacles such as rivers and logs to jump over, it with my design I would have to change the frog's movement logic.  I currently have it set as continuous motion, but if these changes were added I would have to find a way to have the frog jump or hop over onto obstacles.  With time these adjustments could further improve game play for the user.
## Graphics
My current design has extremely simple graphics or squares and rectangles.  The process of creating spitting images of a frog and different cars is possible, but would have to be done bit by bit or with some other kind of plugin.  This potential improvements would increase the aesthetics of the game and would potentially make it more enjoyable to play.  
# Conclusions
This recreation of the popular retro frogger game consists of a player-controlled frog moving across roads in order for it to get back to its pond.  Using the VGA-controller, the player moves the frog in the cardinal directions in order to either win or lose the game.  Being hit by a passing vehicle results in the game ending and a frowny face appearing on the screen.  Reaching the very end results in a win and a smile staring back at you. 
# Works Cited
The modules "_vga_frame_driver_" and "_vga_driver_" were borrowed from a project on Canvas called VGA_ON_DE1_SoC_2024.zip  

# Pictures of Project Features 
## Game Over Screen
![](https://i.imgur.com/VAu9P7Y.jpeg)
## Game Winning Screen
![](https://i.imgur.com/OdhxDdB.jpeg)
## Gameplay Screen
![](https://i.imgur.com/TNJPVCI.jpeg)


