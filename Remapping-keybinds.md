This is supported inside of the Weaver codebase, but the UI isn't implemented yet.

If you'd like to rebind some keys, follow this:

* Find the data directory (on Linux, this is `/home/you/.local/share/weaver`. On Windows, go to `C:\Users\you\AppData\Roaming\weaver`)
* Open the 'sessions.json' file
* Optionally, you should format it so that it's readable to humans. Skip this if it doesn't apply to you.
* Next, here's a small explanation of how the keybinds work.

Keybinds are mapped as table[modifers][key] = action. 'modifiers' are alt, ctrl, and shift. They are combined in alphabetical order, so if you wanted to bind 'Ctrl + Alt + U', it would be 'table[altctrl][u]'.

Keybinds are sorted by source. You probably want the sprite editor, so scroll down until you find the keybind table inside of 'sprite'. Inside the 'keymap' table, there exists another 'keymap' table and an 'actions' table. Edit the inner keymap table. Try to mimic whatever is inside of it. Make sure that all elements have a comma **except** the last item.