this file describes:
- how the app is structured
- how functionality should be implemented because of that architecture

this file does not describe:
- why this architecture was chosen

## Project structure

![image](https://user-images.githubusercontent.com/56509106/189546741-f92bf7a0-7a1a-4fc4-a40c-e8dda9396bc6.png)

Folders:
1. Models - contains classes, which describe form of application data
2. Stores - contains classes, which hold project state of some specific domain.
3. Actions - contains classes, which describe type of stores change and hold data, required to perform this change.
4. Middleware - contains classes, which listen to incoming actions and change stores according to that
5. Logic - contains classes and functions, which change the state of the app. If a middleware is too big, it's functionality is moved to the logic.
6. View - contains classes and helper functions, which display application state on screen and dispatch actions when user changes app state

Separate files: 
1. Game - facade, which setups views of an app
2. main.cpp - entrypoint


