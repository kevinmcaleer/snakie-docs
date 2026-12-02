# Get help as you type

Snakie's editor knows MicroPython. As you type, it suggests what comes next, shows what a function wants, and links your code to the pins on your board. This page shows each helper and how to use it.

## Autocomplete that knows MicroPython

Start typing and Snakie offers the names that fit. The suggestions come from MicroPython's official API (the Raspberry Pi Pico and ESP32 ports, plus MicroPython's standard library), and they follow your own code:

- After `led = Pin(25, Pin.OUT)`, typing `led.` lists `on`, `off`, `toggle` and `value`.
- After `self.i2c = I2C(0, …)`, typing `self.i2c.` lists `scan`, `writeto` and the rest.
- `import machine as m` then `m.` works, and so does `utime.`.
- `from machine import ` lists everything `machine` has.

Some parts of the API only exist on one kind of board. Those suggestions are labelled **RP2 (Pico) only** or **ESP32 only**.

### Keywords, where they make sense

Python keywords autocomplete too: `fro` offers `from`, `imp` offers `import`, and `for x ` offers `in`. Snakie only offers a keyword where it's valid, so `elif` and `else` appear after an `if` block, `return` inside a function, and `break` inside a loop.

## What does this function want?

Type `Pin(` or `pwm.duty_u16(` and a small card shows the parameters, with the one you're typing highlighted.

Point at any name to see its signature and its documentation.

### Your own functions

Point at one of **your own** functions, where it's called or where it's defined, and the card shows:

- its signature, and whether it's a function or a method,
- its parameters, with their types and defaults,
- its docstring,
- every line that uses it, each one a link that jumps there.

Below that come friendly hints, for example a missing docstring, a function nothing calls, or a name that isn't in `snake_case`.

## Jump to where something is defined

Point at a variable, function, class, import or `self.x` attribute to see the line it was defined on, with a **Go to line N** link.

To jump straight there, do any of these:

- right-click and choose **Go to Definition** (or **Peek** to look without leaving your place),
- press **F12**,
- hold **Cmd** (Mac) or **Ctrl** (Windows, Linux, Chromebook) and click the name.

Snakie follows Python's rules: inside a function, its own parameters and variables come first.

## The code and the board light up together

Point at a pin's variable in your code (say `motor_a_speed`), or put the cursor on it. Its pin glows on the mini board with a pulsing ring, its label turns bold, and the other pins dim. The board scrolls to show it.

It works the other way round too: click a used pin on the mini board and the editor jumps to the line that sets it up.

See [Use the Board View](board-view.md) for more on the mini board.

## MicroPython or CircuitPython?

The status bar says which Python you're writing. Tap it (it says **MicroPython** or **CircuitPython**) to switch.

![The MicroPython / CircuitPython menu open from the status bar](../images/runtime-switch.png)

- **On the simulator**, it switches the simulator itself. The help, the suggestions and the Run and Reset wording all switch with it. See [How the simulator works](../explanation/simulator.md).
- **With nothing connected**, it picks which Python you're writing for.
- **On a real board**, it sets which Python the help and suggestions teach. It also offers to put the other Python on the board, or to try it on the simulator instead.

CircuitPython boards never get MicroPython-only suggestions.

## When your program stops with an error

If a Run stops with an error, a card under the console says what went wrong in plain words and what to try. It works offline and needs no AI.

- For a typo in a name, a missing import or a missing colon, the green button fixes it for you (**Ctrl+Z** undoes it). Run again to check.
- **Go to line N** puts the cursor on the line. The line is marked in red until you run again.
- For a library the board hasn't got, **Get libraries** opens the place to install it.
- Closed the card? Right-click the console and choose **Explain this error**, or choose **Explain the last error** in the command palette.

The board's own error text stays in the console above the card, word for word.

## Ask AI, when you want it

Snakie keeps AI out of the way: there is no AI button on screen. When you want it:

- press **Ctrl+I** (**⌘I** on a Mac) to ask about the file you're editing, or
- open the command palette (**Ctrl+Shift+P**, or **F1**), type `ask ai`, and choose **Ask AI about this file** or **Ask AI about the console output**, or
- press **Ask AI about this** on an error's card. That sends only the error and the few lines above it.

The Ask AI panel opens on the right and says what it is sending. Close it with its **✕**. AI uses your own AI account: set it up in **Settings ▸ AI**. The first time, Snakie asks whether you're 18 or older, because most AI services require it.

- **On the desktop**, you can use Claude, ChatGPT (OpenAI), Gemini, Grok or GitHub Copilot. Your key is kept in your computer's keychain.
- **In the browser** (app.snakie.org), you can use Claude, ChatGPT (OpenAI) or Gemini with your own API key. Your browser sends your question straight to that service, and Snakie has no server in between. The key is kept until you close the tab, unless you tick **Save the key on this device**. Don't save it on a shared computer such as a school Chromebook, because anyone using that browser could spend your credit. Use a key with a spending limit.
- **AI is hidden for students.** Teachers and makers see it. You choose your role in **Settings**.
- If a school or work network blocks AI sites, Ask AI says so. Try another network, or the desktop app.

### For teachers: switch AI off for a class

- In the course builder, open **Course settings** and set **AI help for pupils** to **Off in this course**. New courses start with it off. Pupils who open the course from its link see no AI anywhere, including the command palette and AI autocomplete, for as long as that browser tab is open.
- For a school bookmark or class link without a course, add `ai=off`, for example `https://app.snakie.org/?role=student&ai=off`.

This isn't a lock. A pupil who opens Snakie without your link, or on another computer, isn't covered.

## Where to go next

- [Run and stop your code](run-and-stop.md)
- [Find and replace](find-replace.md)
- [Keyboard shortcuts](../reference/shortcuts.md)
