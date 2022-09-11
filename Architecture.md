this file describes:
- how the app is structured
- how functionality should be implemented because of that architecture

this file does not describe:
- why this architecture was chosen

## Project structure

![image](https://user-images.githubusercontent.com/56509106/189546741-f92bf7a0-7a1a-4fc4-a40c-e8dda9396bc6.png)

### Folders:
1. Models - contains classes, which describe only form of application data. They should not contain any logic/view code.
2. Stores - contains classes, which hold project state of some specific domain.
3. Actions - contains classes, which describe type of stores change and hold data, required to perform this change.
4. Middleware - contains classes, which listen to incoming actions and change stores according to that.
5. Logic - contains classes and functions, which change the state of the app. If a middleware is too big, it's functionality is moved to the logic.
6. View - contains classes and helper functions, which display application state on screen and dispatch actions when user changes app state

### Separate files: 
1. Game - facade, which setups views of an app
2. main.cpp - entrypoint

### Common mistakes

This app is based on [flux architecture](https://www.freecodecamp.org/news/an-introduction-to-the-flux-architectural-pattern-674ea74775c9/).

It is unnatural at first, and people sometimes make mistakes when they use it.

To use it effectively, avoid those mistakes:
1. actions != events. actions describe **type of change** to the state, events describe **what** happened in the system. The difference is that actions are tied to state, while events are not. Because of that every action you create should act on state, otherwise it will be an event. That separation is required to avoid confusion.
2. store should contain only information, which you'd like to serialize or share between multiple components. Don't move everything from local state into store, because that will unnecessarily increase complexity
3. all UI code is present in VIEWS ONLY. 







