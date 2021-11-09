# wInput API Reference

### input_check(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action is currently held down.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action is currently held down.

&nbsp;

### input_check_pressed(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action has just been pressed.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action has just been pressed.

&nbsp;

### keyboard_check_released(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action has just been released.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action has just been released or not.

&nbsp;

### input_check_double(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action has just been double pressed AND held down.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action has just been double pressed AND held down.

&nbsp;

### input_check_double_pressed(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action has just been double pressed and NOT held down.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action has just been double pressed and NOT held down.

&nbsp;

### input_check_double_released(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action has just been double pressed AND released.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action has just been double pressed AND released.

&nbsp;

### input_check_long(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns true if the given action was held down for a certain amount of time.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** If the action was held down for a certain amount of time.

&nbsp;

### input_check_analogue(action_index, player[OPTIONAL]) ⇒ <code>real</code>
Returns the analogue value associated with that action.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** The analogue value associated with that action, between 0 and 1.

&nbsp;

### input_check_hold_time(action_index, player[OPTIONAL]) ⇒ <code>bool</code>
Returns how long the given action was held down for.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action that should be checked.|
|player [OPTIONAL]|real|The player this action should be checked for. Defaults to 0.|

**Returns:** How long the given action was held down for, in frames.

&nbsp;

### input_get_last_pressed(player[OPTIONAL]) ⇒ <code>real</code>
Gets the last pressed action's index.

|Param|Type|Description|
|---|---|---|
|player [OPTIONAL]|real|The player the last pressed action should be gotten for. Defaults to 0.|

**Returns:** The last pressed action's index.

&nbsp;

### input_get_type() ⇒ <code>input_type</code>
Gets the last pressed action's type.

**Returns:** The last pressed action's type.

&nbsp;

### input_action_add(player_index, action_index, keyboard_key[OPTIONAL], gamepad_button[OPTIONAL], mouse_button[OPTIONAL])
Add a new action to the input system.

|Param|Type|Description|
|---|---|---|
|player_index|real|The player this action is attached to. All players must have the same amount of actions.|
|action_index|real|The index used to identify this action. Using an enum is recommended.|
|keyboard_key [OPTIONAL]|keyboard_key|The keyboard key mapped to the action.|
|gamepad_button [OPTIONAL]|gamepad_button|The gamepad_button mapped to the action.|
|mouse_button [OPTIONAL]|mouse_button|The mouse_button mapped to the action.|

&nbsp;

### input_action_remap(player_index, action_index, keyboard_key[OPTIONAL], gamepad_button[OPTIONAL], mouse_button[OPTIONAL])
Changes the inputs for an already existing action.

|Param|Type|Description|
|---|---|---|
|player_index|real|The player this action is attached to. All players must have the same amount of actions.|
|action_index|real|The index used to identify this action. Using an enum is recommended.|
|keyboard_key [OPTIONAL]|keyboard_key|The keyboard key mapped to the action.|
|gamepad_button [OPTIONAL]|gamepad_button|The gamepad_button mapped to the action.|
|mouse_button [OPTIONAL]|mouse_button|The mouse_button mapped to the action.|

&nbsp;

### input_action_link(from, to)
Links an action to another one, so all the checks for the linked actions return same as the one it's linked to.

|Param|Type|Description|
|---|---|---|
|from|real|The action that's going to get linked from.|
|to|real|The action that's going to get linked to.|

&nbsp;

### input_action_get_keyboard_key(action_index, player[OPTIONAL]) ⇒ <code>keyboard_key</code>
Gets the keyboard key assigned to an action.

|Param|Type|Description|
|---|---|---|
|action_index|real|The action we want the keyboard key of.|
|player [OPTIONAL]|real|The player we want to get the keyboard key for. Defaults to 0.|

**Returns:** The keyboard key that's assigned to this action.

&nbsp;

### input_action_get_gamepad_button(action_index, player[OPTIONAL]) ⇒ <code>gamepad_button</code>
Gets the gamepad button assigned to an action.

|Param|Type|Description|
|---|---|---|
|action_index|real|The action we want the gamepad button of.|
|player [OPTIONAL]|real|The player we want to get the gamepad button for. Defaults to 0.|

**Returns:** The gamepad button that's assigned to this action.

&nbsp;

### input_action_get_mouse_button(action_index, player[OPTIONAL]) ⇒ <code>mouse_button</code>
Gets the mouse button assigned to an action.

|Param|Type|Description|
|---|---|---|
|action_index|real|The action we want the mouse button of.|
|player [OPTIONAL]|real|The player we want to get the mouse button for. Defaults to 0.|

**Returns:** The mouse button that's assigned to this action.

&nbsp;

### input_system_init(player_count[OPTIONAL])
Initializes the input system.

|Param|Type|Description|
|---|---|---|
|player_count [OPTIONAL]|real|The number of players the game will support. Defaults to 1.|

&nbsp;

### input_system_start()
Starts the input system so the checks can be used.

&nbsp;

### input_system_destroy()
Destroys all the data structures used for the input system.

&nbsp;

### input_system_update()
Updates the input system. Should be running at the Begin Step event.

&nbsp;

### input_system_async()
Changes the input type if a gamepad is connected or disconnected. Should be running at the Async System event.

&nbsp;

### input_system_set_player_count(player_count)
Sets the number of players in the input system.

|Param|Type|Description|
|---|---|---|
|player_count|real|The number of players in the input system.|

&nbsp;

### input_system_set_analog_threshold(analog_threshold)
Sets the threshold analog sticks need to pass to count as digital inputs.

|Param|Type|Description|
|---|---|---|
|analog_threshold|real|The threshold analog sticks need to pass to count as digital inputs.|

&nbsp;

### input_system_set_axis_deadzone(axis_deadzone)
Sets the deadzone for the analog sticks.

|Param|Type|Description|
|---|---|---|
|axis_deadzone|real|The deadzone for the analog sticks.|

&nbsp;

### input_system_set_double_press_delay(double_press_delay)
Sets the window for your double presses to count as double presses.

|Param|Type|Description|
|---|---|---|
|double_press_delay|real|The window for your double presses to count as double presses.|

&nbsp;

### input_system_set_long_press_threshold(long_press_threshold)
Sets how long it should take for hold checks to return true after starting to hold an input.

|Param|Type|Description|
|---|---|---|
|long_press_threshold|real|How long it should take for hold checks to return true after starting to hold an input.|

&nbsp;

### input_system_set_tick_speed(tick_speed)
Sets the tick speed for the internal timers, which is used for things like holding down inputs, double pressing, and recording.

|Param|Type|Description|
|---|---|---|
|tick_speed|real|The tick speed for the internal timers.|

&nbsp;

### input_system_set_block_mouse_input_when_unfocused(block)
Sets if the mouse input should be blocked when the game window is unfocused, in order to prevent accidental game input.

|Param|Type|Description|
|---|---|---|
|block|bool|Whether if the mouse input should be blocked when the game window is unfocused, or not.|

&nbsp;

### input_system_get_player_count() ⇒ <code>real</code>
Gets the number of players in the input system.

**Returns:** The number of players in the input system.

&nbsp;

### input_system_get_analog_threshold() ⇒ <code>real</code>
Gets the threshold analog sticks need to pass to count as digital inputs.

**Returns:** The threshold analog sticks need to pass to count as digital inputs.

&nbsp;

### input_system_get_axis_deadzone() ⇒ <code>real</code>
Gets the deadzone for the analog sticks.

**Returns:** The deadzone for the analog sticks.

&nbsp;

### input_system_get_double_press_delay() ⇒ <code>real</code>
Gets the window for your double presses to count as double presses.

**Returns:** The window for your double presses to count as double presses.

&nbsp;

### input_system_get_long_press_threshold() ⇒ <code>real</code>
Gets how long it should take for hold checks to return true after starting to hold an input.

**Returns:** How long it should take for hold checks to return true after starting to hold an input.

&nbsp;

### input_system_get_tick_speed() ⇒ <code>real</code>
Gets the tick speed for the internal timers, which is used for things like holding down inputs, double pressing, and recording.

**Returns:** The tick speed for the internal timers.

&nbsp;

### input_system_get_block_mouse_input_when_unfocused() ⇒ <code>bool</code>
Gets if the mouse input should be blocked when the game window is unfocused, in order to prevent accidental game input.

**Returns:** Whether if the mouse input should be blocked when the game window is unfocused, or not.

&nbsp;

### input_action_get_name(action_index, brackets[OPTIONAL], player[OPTIONAL])
Returns the name of an action, based on the active input type's naming scheme. Returns empty if the game is playing an input recording.

|Param|Type|Description|
|---|---|---|
|action_index|real|Index of the action.|
|brackets [OPTIONAL]|bool|If the returned string should be wrapped with brackets or not. Defaults to false.|
|player [OPTIONAL]|real|The player this action's name should be returned for. Defaults to 0.|

&nbsp;

### keyboard_get_key_name(key_index) ⇒ <code>string</code>
Returns the name of a keyboard key.

|Param|Type|Description|
|---|---|---|
|key_index|keyboard_key|Index of the keyboard key.|

**Returns:** Name of the keyboard key.

&nbsp;

### gamepad_get_button_name(button_index) ⇒ <code>string</code>
Returns the name of a gamepad button, based on Xbox naming scheme.

|Param|Type|Description|
|---|---|---|
|button_index|gamepad_button|Index of the gamepad button.|

**Returns:** Name of the gamepad button.

&nbsp;

### mouse_get_button_name(button_index) ⇒ <code>string</code>
Returns the name of a mouse button

|Param|Type|Description|
|---|---|---|
|button_index|mouse_button|Index of the mouse button.|

**Returns:** Name of the mouse button.

&nbsp;

### input_recording_start(player[OPTIONAL])
Starts recording all the inputs of a certain player.

|Param|Type|Description|
|---|---|---|
|player [OPTIONAL]|real|The player the inputs will be recorded for. Defaults to 0.|

&nbsp;

### input_recording_stop(player[OPTIONAL]) ⇒ <code>string</code>
Stops recording all the inputs of a certain player.

|Param|Type|Description|
|---|---|---|
|player [OPTIONAL]|real|The player the input recording will be stopped for. Defaults to 0.|

**Returns:** All the inputs recorded in a string format.

&nbsp;

### input_recording_play(recording, callback[OPTIONAL], player[OPTIONAL])
Plays back an input recording from a string.

|Param|Type|Description|
|---|---|---|
|recording|string|The input recording that should be played back, as a string.|
|callback [OPTIONAL]|method|The method that should be called after the recording is done.|
|player [OPTIONAL]|real|The player the input recording will played for. Defaults to 0.|

&nbsp;

### input_is_recording() ⇒ <code>bool</code>
Returns whether if inputs are getting recorded or not.

**Returns:** Whether if inputs are getting recorded or not.

&nbsp;

### input_is_playing() ⇒ <code>bool</code>
Returns whether if there's a recording playing back or not.

**Returns:** Whether if there's a recording playing back or not.

&nbsp;

### mouse_in_window() ⇒ <code>bool</code>
Returns whether if the mouse is within the boundaries of the game window or not. Always returns true on the HTML5 export.

**Returns:** Whether if the mouse is within the boundaries of the game window or not.