# Summary
This page takes an indepth look at how the StateStack Architecture is implemented.

### Classes Covered
1. StateStack
2. State
3. Game State
4. Pause State
5. Menu State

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
    - Update states of objects that are to be updated based on player input
3. Draw
    - After updating, draws the objects to the window

The application class, which contains the main game loop, compositionally contains the StateStack object. The StateStack object contains the stack data structure of State Objects. Each State Object contains the handleEvent, Update, and Draw function. This allows each state to have their own functionality. A state is active if it is on the top level of the stack.

#### State Transitions
States must request a state change by calling the following functions.
1. requestStackPush
2. requestStackPop
3. requestStateClear
    - This will remove all states from the stack, essentially exiting the main game loop

This will add the request to a list. After we are done with a game loop iteration, the statestack will call the function applyPendingChanges() where it will then apply the changes to the underlying stack data structure.
