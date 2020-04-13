# Welcome to the Snake wiki!

## **About Snake**
Snake is a simple computer game program that requires the users to control a "snake" in the screen to obtain as many "apples" spawned in the map. As the "snake" consumes each "apple", the length of the snake will increase and thus, making it harder for the user to control. If the user hits a wall or any part of its body, the game would end.

## **Code Explanation**
The program starts off by initialising all the variables needed by various components of the program. As the program would utilise coordinates to place certain elements on the terminal, a new composite Datatype called Position was created, which contains 2 integer variables, dictating the position in rows and columns. The implementation can be seen below:

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/PositionStruct.png]]

Next, the layout of the map and behavioural actions the user can make, were determined before any user actions can take place. The positions of each obstacle are initialised and stored in a list and from there, each obstacle is drawn, by writing the “=” symbol, on the terminal based on the positions given. The position of the “Snake” body is placed in a Queue using the Position datatype are initialised under the name”snakeElements”. Then, a “for” loop is used to draw the snake on the board using the “*” symbol. 

Then, the position of the “food” is initialised by randomly generating numbers for its respective rows and columns position. The indicator for the “Food” element is the “@” symbol.

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/PositionFood.png]]

### Main Game Loop
**Controlling the snake’s movement**

During the start of the game, the users would use the arrow keys to control the movement of the snake and the program would capture that input and change the “direction” variable accordingly. Whenever the snake changes direction, the position of the snakehead will be changed to contain the new Position values. 

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/GetKeyEntered.png]]

The program also checks if the snake has gone out of the game border and reassigns the snakehead to appear at the opposite end of the game border if it does happen. 

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/SnakeNewHead.png]]

Next, the program checks if the snake has hit an obstacle or hit its own body by checking the contents of the snakeElements variable and obstacles variable respectively. If it does, it will bring the game to a halt and output a message showing the game is over and the amount of points accumulated by the user.

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/SnakeHitsObstacle.png]]

For every loop iteration, the position of each part of the snake’s body is refreshed to contain newer coordinates and the snake’s head will be placed at the end of the queue as always. Based on the direction the snake is moving, the head would face different directions and thus, will look different in each direction

**Food Component**

To determine if the snake “consumes” the food, the program checks if the position for the snake’s head is the same with the food’s position. If it is, it will trigger an action to generate a new position for the food to be placed and resets the “lastFoodTime” variable. At the same time, new obstacles would be added when this happens.

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/SnakeConsumeFood.png]]

If the food is not consumed before the given time limit, set in the “foodDisappearTime” variable, the position of the food would randomised again and the variable “lastFoodTime” is reset.

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/FoodTimeout.png]]

If it doesn’t consume any food, the snake will continue moving and whitespaces would be left behind based on the last position of the start of the snake.

[[https://github.com/ECLegend10/Snake/blob/master/CodeScreenshots/MovingTheSnake.png]]


## **List of Functional Issues**
1. The game starts upon launching. Should have a welcome screen and wait for players to press starts.
2. The program terminates upon players losing (e.g. hit onto obstacle). Should have an end screen. 
3. Users are able to key in character into the console when "food" appears (@_). 
4. Sometimes "food" appears very far away from the snake, makes the snake impossible to get to the food.
5. When the snake moves horizontally, the body is longer than when it moves vertically.

## **List of extension ideas**

