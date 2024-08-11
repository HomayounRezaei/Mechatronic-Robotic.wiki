# ROS
## **Part 1: Draw character with turtles!**
_In this project, I want you to draw some characters with turtlesim turtles. As you know turtlesim is the 2D simulator of ROS which gives you plenty of options to implement your ideas or develop current algorithms. In this simulator, there is a controllable turtle that is the main element of this project._
_For each of you, two characters have been specified which are available in the attached Excel file. For this part of your project use as many turtles as you need to form the specified characters. A sample is provided in the Figure 1._

![image](https://github.com/user-attachments/assets/8be1c52e-b833-4190-902e-3d5f4a03f8a1)

My characters were J, θ.

Code description:

spawn_turtle function:

This function creates a new turtle at the position specified by (x, y) and the angle theta and gives it a specific name. First it waits for the spawn service to be ready and then spawns the turtle. If the service fails, it logs an error message.

function kill_turtle:

This turtle function deletes the entity with the given name. First, it waits until the kill service is ready, and then it deletes the turtle. If the service fails, it logs an error message.

main function:

First, it creates a new node, then deletes the default turtles created by turtlesim, then specifies different positions to form the two characters J, θ.
Then it creates the turtles in the said positions to form the characters and adds their names to the turtle_name list.
Finally, it stores the names of all created turtles in the vertex parameter service.

**Output:**

![image](https://github.com/user-attachments/assets/b468841b-0e2c-4836-80dd-1d28f17bc23c)

## **Part 2: Rotating the turtles!**

function rotate_turtles:

First, it creates a new node called rotating_node, then retrieves the names of the turtles stored in the ROS parameter server. If this parameter exists, it will get the names of the turtles and display them in the log. Otherwise, it logs a warning message and the function terminates.
Next, it creates a publisher for each turtle that sends Twist messages to the /name/cmd_vel topic. These publishers are stored in a dictionary called publishers.
In the next section it sets the propagation rate of the messages to 10 Hz and creates a Twist message that has an angular velocity of 1.0. This angular velocity causes the turtles to rotate.
In the While loop, the Twist message is sent to all turtles as long as the ROS node is not shut down. For each turtle, a Twist message is issued and a log message is displayed. The program then pauses for the specified amount of time (0.1 seconds) to maintain a rate of 10 Hz.

Main function:

In this section, if the program is executed directly, the function rotate_turtles is called. If an exception of type ROSInterruptException occurs (for example, when the user stops the program by pressing Ctrl+C), the program terminates without error.
