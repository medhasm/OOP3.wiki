# How its work !

at first you have to choose a leve you want (from 0 to 23)

when you press in frame you have to enter the next node number for the robot 

* public Game_Client:  Default constructor.

* public void paint(Graphics g) - Paint GUI,  Graphics2D- these variables are used for double buffering that disable frame flickering.

* private void paintFruits(Graphics2D g) - This function draws the fruits.
* private void paintRobots(Graphics2D g) - This function draws the robots.
* public void mouseClicked(MouseEvent e) -
1. This function is relevant for manual mode, when the user click on the screen a MouseEven is caught.
2. The user insert for each robot the next destination node.
3. Robot next node destination allocation is allowed if and only if the robot destination is -1,
4. Robot destination equal to -1 in two options:
    1. The robot reached the previous destination allocation
    2. At the start of the game all robots destinations are set to -1.
5. Only neighbors nodes, source node and destination share an edge, are valid for robot movement.
6. New destination is set by the chooseNextEdge function from the game server.

 