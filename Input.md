# Working with Input

## The Input Table

**Input** is a table containing all the functions required to check for different kinds of keyboard and mouse input from the user.

### - bool Input.IsKeyDown (Keycode key)
Returns true for every frame that the specified _key_ is pressed.

### - bool Input.IsKeyPressed (Keycode key)
Returns true the first frame that the specified _key_ is pressed.

### - bool Input.IsMousePressed (int button)
Returns true for every frame that the specified mouse _button_ is pressed. (0 is left-click, 1 is right-click, 2 is middle-click)

### - pair Input.GetMousePosition ()
Returns the position of the mouse cursor in window pixel coordinates (where 0.0 is considered to be the bottom-left position of the window)


## Keycodes

**Keycode** is an enumerator containing the name of all the keys available on a standard keyboard.
Examples of accessing keycodes:
* Keycode.A
* Keycode.Space
* Keycode.LeftAlt
* Keycode.F2
* Keycode.Enter
* Keycode.Left
* Keycode.Keypad7