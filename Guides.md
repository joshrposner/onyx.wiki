# Onyx - Guides
Boring old documentation for every function can be found in the code headers themselves. However, here, you will find useful guides covering the use of the library and it's main classes.  
- [Window Guide](#window-guide)
- [Input Guide](#input-guide)
- [Rendering Guide](#rendering-guide)
- [Debugging Guide](#debugging-guide)

# Window Guide
Windows are represented by an object of the `Window` class. The library must be initialized before creating a window.  
[Window Properties](#window-properties) | [How to Use](#how-to-use) | [Useful Functions](#useful-functions) | [Window Icons](#window-icons)

### Window Properties
Windows are created with the `WindowProperties` struct, containing many useful options, most of which can be changed at any time. The properties are as follows:
- `title`: The title of the window.
- `width`: The width of the window.
- `height`: The height of the window.
- `position`: The position of the window in screen coordinates, where (0, 0) is the top-left.
- `resizable`: Whether the window can be resized by the user.
- `visible`: Whether the window is visible or hidden (hidden is different than minimized, it's completely hidden).
- `focused`: Whether the window is focused by the user.
- `fullscreen`: Whether the window is fullscreen.
- `decorated`: Whether the window is decorated, meaning there is a border & widgets.
- `topmost`: Whether the window is topmost, AKA always-on-top / floating.
- `focusOnShow`: Whether the window becomes focused by the user when it is shown.
- `nSamplesMSAA`: The number of samples for Multi Sample Anti Aliasing.
- `opacity`: The opacity of the window & its decorations.
- `backgroundColor`: The background color of the window. This is the color it's cleared to at the beginning of a frame.  

### How to Use
Once a window is created using the constructor with a `WindowProperties` struct as its argument, it must be initialized using `init()` to initialize OpenGL (if another window has not already initialized it). Once the window is initialized, it can be displayed and used to render to. To create a mainloop for rendering to the window, loop while `isOpen()` is true. In the loop, call `startRender()`, render, and then call `endRender()`. Dispose of the window before the library is terminated.  
```cpp
Onyx::Window window(Onyx::WindowProperties{/*...*/});  // need to have C++17 or higher to initialize WindowProperties struct anonymously like this
window.init();

// ...

while (window.isOpen())
{
    // stuff that needs to be done every frame - input handling, object transformations, etc...
    window.startRender();
    // render...
    window.endRender();
}

// ...

window.dispose();
```

### Useful Functions
```cpp
void maximize();
void minimize();
void restore(); // restores window from maximized/minimized state
void requestAttention(); // requests attention from the user. Use to notify user of an event without interrupting.
// getters & setters for properties
int getFrame(); // returns the current frame #
int getFPS(); // returns the current frames per second
double getDeltaTime(); // returns the time since the last frame (in seconds)
void fullscreen(); // sets to fullscreen mode
void windowed(); // sets to windowed mode
// most settings where it's either on/off also have a toggle function
```

### Window Icons
Window icons are created with the `WindowIcon` class. Create a window icon with its static `Load` function, which takes an initializer list of file paths (strings). Multiple filepaths allows for different resolutions, because the automatic scaling sucks. The most appropriate size will be used when possible. The icon of a window can simply be set with `setIcon`. The icon can be dispose after it is set to the window's icon.
```cpp
// window creation...

Onyx::WindowIcon icon = Onyx::WindowIcon::Load({
    Onyx::Resources("icons/icon-16x.png"), // example paths
    Onyx::Resources("icons/icon-24x.png"),
    Onyx::Resources("icons/icon-32x.png"),
    Onyx::Resources("icons/icon-48x.png"),
    Onyx::Resources("icons/icon-256x.png"),
});

window.setIcon(icon);
icon.dispose();
```  

# Input Guide  
Input handling is done with an `InputHandler` object. After creating an object, it must be linked to a window with `Window::linkInputHandler()`.
Every frame, `update()` must be called on the input handler. This updates deltas and key cooldowns.  
[Keyboard Input](#keyboard-input) | [Mouse Input](mouse-input) | [Cooldowns](#cooldowns)

### Keyboard Input
Keys are represented by the `Key` enum. All keys have a current _state_, represented by the `KeyState` enum. States may be any of the following:  
```cpp
KeyState::Untouched // all keys & mouse buttons start with this
KeyState::Release
KeyState::Press // whether the key/button is held down, not long enough to be considered repeated
KeyState::Repeat // whether the key/button is held down long enough to be considered repeated
```  

You can query the state of a key with any of the following `InputHandler` member functions:  
```cpp
KeyState getKeyState(Key);
bool isKeyPressed(Key);
bool isKeyRepeated(Key);
bool isKeyDown(Key); // pressed OR repeated
```

### Mouse Input
Mouse buttons are represented by the `MouseButton` enum. They have `KeyState`s just like keys, and their states can be queried in pretty much the exact same way:  
```cpp
KeyState getMouseButtonState(MouseButton);
bool isMouseButtonPressed(MouseButton);
bool isMouseButtonRepeated(MouseButton);
bool isMouseButtonDown(MouseButton); // pressed OR repeated
```  

The position of the cursor in screen coordinates, where (0, 0) is the bottom-left of the window, can be accessed with `getMousePos()`, returning a 2-component double vector of coordinates. The change in mouse position since the last update can be accessed with `getMouseDeltas()`, and the change in scrolling since the last update can be accessed with `getScrollDeltas()`, both also returning a `DVec2`.  

### Cooldowns
Cooldown durations can be put in place for any key or mouse button. To add a cooldown, use `setKeyCooldown(Key, float)` and `setMouseButtonCooldown(MouseButton, float)`, the second argument being the cooldown duration in seconds. After a cooldown is set, it will be in place permanently until otherwise set. The key/mb's state will remain accurate, regardless of cooldowns, but state-querying functions that return a boolean will factor in the cooldown, and they will return true if the key/mb is down and the cooldown has run out, but if the cooldown has not run out they will return false.  

# Rendering Guide  

# Debugging Guide
