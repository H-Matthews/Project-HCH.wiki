# Summary
This page takes an indepth look at how the SceneGraph is implemented and what it does.

### Classes Covered
1. SceneNode

### In-depth Knowledge

#### General Idea
The SceneGraph is a tree data structure that will contain all of our entities in the game. Each iteration, we will traverse the tree with a a draw call, and a update call. 

SceneNode Layers is an important concept to the Scene Graph. Note that in games, drawing priority is a necessity and must always be taken into consideration. The SceneNode layers will define our drawing priority. The right most node layer will always be drawn on top of its left side. For example, one layer will be called the background layer, where each of its children will be an entity sprite that make up the background. This Layer will be the left most node of the tree, because it HAS to be drawn first or else we will cover up all of our objects on the screen.

##### SceneGraph Layers
1. Background Layer
    - Simply, the background layer could be a Rectangular sprite. However, I imagine that this will grow to be more complex.
2. Player Layer
    - Renders anything related to the Player

There will be more layers in the future.