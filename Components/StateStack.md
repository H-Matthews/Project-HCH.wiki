# Summary
This page takes an indepth look at how the StateStack Architecture is implemented.

### Classes Covered
1. StateStack
2. State
3. Game State
4. Pause State
5. Menu State

### Class Diagram
[[/images/StateStack_ClassDiagram.png]]

### In-depth Knowledge

#### General Idea
The StateStack Class contains a Stack data structure, it uses a Vector implementation. At all times, there will be at least one valid state on the stack while the program is running. When all states are taken off of the stack the program will exit the main game loop.

Here are the three of the most common states that our program could be in. There will probably be more added later.
1. Menu
2. Game
3. Pause

#### Main Game Loop
To understand the capabilities of the StateStack, its important to know how the main game loop works.

The main game loop will continously call these three functions:
1. Handle Event
    - Handles the key presses issued by the Player.
2. Update
    - Applys game logic to our objects. Usually due to a key the player has pressed.
3. Draw
    - Renders the game objects to our window

The application class, which contains the main game loop, compositionally contains the StateStack object. The StateStack object contains the stack data structure of State Objects. Each State Object contains the handleEvent, update, and draw functions. This allows each state to have their own functionality. A state is "active" if it is on the top level of the stack.

#### State Transitions
States must request a state change by calling the following functions.
1. requestStackPush
2. requestStackPop
3. requestStateClear
    - This will remove all states from the stack, essentially exiting the main game loop

This will add the request to a list. After we are done with a game loop iteration, the statestack will call the function applyPendingChanges() where it will then apply the changes to the underlying stack data structure.


#### Flow
The single StateStack object is in the Application Class. 

Flow:
1. Application Class calls mStateStack.handleEvent(), mStateStack.update(), mStateStack.draw()
2. The StateStack, then looks at the top of the stack and determines what state is there.
3. It grabs that state and calls the States corresponding primary function. For example, if we are in the function mStateStack.handleEvent and the Menu State is on the top of the Stack. It will call the MenuState::handleEvent function.
