# Greetings
Welcome to CSCI 1250! This wiki format will be the format for many of your assignments in this course. Follow the instructions carefully, and make sure to review the Submission section at the end. Good luck :) 

## Assignment: Creating an NPC Behavior Script

### Overview
In your first assignment, you'll be designing a simple behavior script for a Non-Player Character (NPC) in a video game. They're an evil little imp named Tabasco.

<p align = "center">
<img src="https://github.com/user-attachments/assets/ddfc036d-8942-46d8-83e1-9fbba37a78c8" width = 100 alt="NPC art by William H. Rochelle">
</p>

$${\color{red}Tabasco}$$

Tabasco will have to make decisions based on the player's actions and the environment, such as following the player, attacking, or fleeing when health is low.

### Objectives
- Develop an understanding of basic algorithmic thinking.
- Write pseudocode to simulate Tabasco's behavior in a game.
- Apply conditional statements, loops, and simple variables to model decision-making.

### Instructions

#### 1. **Scenario Setup**:
- Tabasco is a mischievous imp in a medieval fantasy game, and can perform the following actions:
    - **Follow the player** if the player is nearby.
    - **Attack the player** if the player is within attack range.
    - **Flee** if Tabasco’s health is below a certain threshold.
    - **Idle** if the player is not nearby or Tabasco is not in danger.

#### 2. **Behavior Script Requirements**:
- Tabasco should check their environment to determine what action to take.
- Use pseudocode to outline the logic of Tabasco’s decision-making process.
- Include conditional statements to handle different scenarios.

#### 3. **Pseudocode Example**:
- Here’s a basic structure to get you started:
   
```plaintext
# Here is an example of a comment!
// Here is another example of a comment!

Initialize Tabasco's health to 100
Initialize Tabasco's state to "Idle"

While game is running:
    If player is within follow range:
        Set Tabasco's state to "Follow Player"
    Else If player is within attack range:
        If Tabasco's health is above 30:
            Set Tabasco's state to "Attack Player"
        Else:
            Set Tabasco's state to "Flee"
    Else:
        Set Tabasco's state to "Idle"
       
    Perform action based on Tabasco's state:
        If state is "Follow Player":
            Move Tabasco towards player
        Else If state is "Attack Player":
            Reduce player health
        Else If state is "Flee":
            Move Tabasco away from player
        Else If state is "Idle":
            Tabasco does nothing
```

#### 4. **Your Tasks**:
- Create your own pseudocode script for Tabasco's behavior. Feel free to use the previous example as a starting point, but add more complexity, such as checking Tabasco's inventory for weapons, detecting multiple players, or interacting with objects in the environment.
- Make sure to comment your pseudocode to explain what each section does.

ℹ️ You can signify that a line of pseudocode is a comment by appending it with a ```#``` symbol or a ```//``` symbol.

- Choose **one** of your sections and create a flowchart (may use [Diagrams.net](diagrams.net) to do this) that corresponds to the pseudocode. An example follows.

```plaintext
Perform action based on Tabasco's state:
    If state is "Follow Player":
        Move Tabasco towards player
    Else If state is "Attack Player":
        Reduce player health
    Else If state is "Flee":
        Move Tabasco away from player
    Else If state is "Idle":
            Tabasco does nothing
```
ℹ️ The above pseudocode can be mapped to the following flowchart.

<p align="center">
<img src="https://github.com/user-attachments/assets/642ad797-2012-4482-8147-4fa51ef918b0">
</p>

ℹ️ Remember the flowchart symbols (listed below) have specific meaning in the logic of the algorithm.

| Symbol        | Name         | Function                                                        |
| ------------- | ------------ | --------------------------------------------------------------- |
| Oval          | Start/end    | An oval represents the start or end point of the logic          |
| Arrow         | Next         | An arrow is a connector that shows relationships between shapes |
| Parallelogram | Input/output |  A parallelogram represents input or output                     |
| Rectangle     | Process      | A rectangle represents a process or action                      |
| Diamond       | Decision     | A diamond indicates a decision or condition                     |

#### 5. **Submission**:
- Add your pseudocode to a ```.txt``` file called ```last_first_assignment1_pseudocode.txt```, replacing ```last``` and ```first``` with your last and first name, respectively.
- Export your flowchart as a ```PNG``` file called ```last_first_assignment1_flowchart.png```, replacing ```last``` and ```first``` with your last and first name, respectively.
- Submit your ```.txt``` file and ```.png``` file to the D2L drop box by the specified due date.
- Be creative and think about how the Tabasco should react in various game situations!

# Conclusion
Thank you for completing this assignment! Tabasco has to go back to the Inferno, but he'll be back! 😈
