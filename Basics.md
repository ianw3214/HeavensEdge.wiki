# Basics

This page explains the basic building blocks of the engine and shows how to use each different part.

# The Engine

The engine holds the current **state** of the game, which will be explained in the next block. The engine also contains 3 important functions: *handleEvents*, *render*, and *update*, which essentially just calls the respective 3 functions in the current state.

The engine class also holds 2 important variables, the **deltaTime** and **running** boolean. *deltaTime* is a float that represents the time difference between each update and can be used to calculate how much a sprite should move each frame etc. The *running* boolean tells the game whether the engine should keep running or if it should quit. 

```c++
// example use of Engine to create a basic game loop
int main(int argc, char* argv[]){
    Engine game(WINDOW_WIDTH, WINDOW_HEIGHT);
    // Menu* test = new Menu();
    Level* test = new Level("levels/test.txt");
    // return an error if the engine can't initialize with the starting level
    if(!game.init(test)){ return 1; }
    while(game.isRunning()){
        game.handleEvents();
        game.render();
	game.update();
    }
    game.cleanUp();
    return 0;
}
```

# States

A State is a base class that provides a template for building more game states. It has the 3 important functions: *handleEvents*, *render*, and *update* which is called by the engine every loop. 

// explain the methods here...