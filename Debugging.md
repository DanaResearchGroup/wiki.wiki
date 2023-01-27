# VSCode Debugging

## What is debugging?

It is the process of finding a bug in a code and resolving it. During a code execution, the debugger application will interfere with it and provide you with information what is happening 'under the hood'. This facilitates the process of detecting and fixing bugs in a program

## How do I debug?

Debugging is a learned skill that needs to be refined over time. To begin learning to debug, you will need an IDE, such as [VSCode](https://code.visualstudio.com/download).

Once you have installed and started up VSCode, you will need to familiarise yourself with the VSCode UI.

![UI](https://code.visualstudio.com/assets/docs/getstarted/userinterface/hero.png)

### Basic Layout

VS Code comes with a simple and intuitive layout that maximizes the space provided for the editor while leaving ample room to browse and access the full context of your folder or project. The UI is divided into five areas:

- Editor - The main area to edit your files. You can open as many editors as you like side by side vertically and horizontally.
- Side Bar - Contains different views like the Explorer to assist you while working on your project.
- Status Bar - Information about the opened project and the files you edit.
- Activity Bar - Located on the far left-hand side, this lets you switch between views and gives you additional context-specific indicators, like the number of outgoing changes when Git is enabled.
- Panels - You can display different panels below the editor region for output or debug information, errors and warnings, or an integrated terminal. Panel can also be moved to the right for more vertical space.

Each time you start VS Code, it opens up in the same state it was in when you last closed it. The folder, layout, and opened files are preserved.

Open files in each editor are displayed with tabbed headers (Tabs) at the top of the editor region. To learn more about tabbed headers, see the Tabs section below.

> **Tip:** You can move the Side Bar to the right hand side (View > Move Side Bar Right) or toggle its visibility (Ctrl+B).

For more information on the UI - Visit the [VSCode User Interact website](https://code.visualstudio.com/docs/getstarted/userinterface#_basic-layout)

## Debugging Python

For debugging a Python script, you will need to ensure you have installed the Python extension on your VS Code. Paste the following code into your terminal to ensure that the required packages are installed.

```console
code --install-extension ms-python.isort
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-toolsai.jupyter
code --install-extension ms-toolsai.jupyter-keymap
code --install-extension ms-toolsai.jupyter-renderers
code --install-extension ms-toolsai.vscode-jupyter-cell-tags
code --install-extension ms-toolsai.vscode-jupyter-slideshow
```

You will now see the 'Run and Debug' option in the 'Activity Bar'

<div align="center">

<img src=https://i.imgur.com/iPgSdky.jpg>

</div>

This is where the magic happens. Once you enter the 'Run and Debug' section, you will be presented with the 'Run and Debug' panel.

<div align="center">

<img src=https://imgur.com/z2ACIqO.jpg>

</div>

As this is your first time operating it, there will be no saved configurations and it will display likeso.

Now, you can click the text that say `... create a launch.json file` in the panel. This will prompt you with which programming language you want to use. Choose Python.

The window will change and now you will see the default configurations, saved in a `launch.json` file.

<p align="center">

<img src=https://i.imgur.com/S8Iy7TA.jpg>

</p>

This file determines *which file* you want to debug and *how* you want to debug it.

- **name**: This is how you define the name of the configuration. It can be whatever you want it to be.
- **type**: Determines which programming language you are using. Should show `python`
- **request**: The request type of this launch configuration. Currently, `launch` and `attach` are supported. We will stick with `launch`.
- **program**: Executable or file to run when launching the debugger. In other words, this configuration will debug depending on which python file is in focus or ***you***.
- **consonle**: Determines which kind of console to use, for example, `internalConsole`, `integratedTerminal` or `externalTerminal`. Recommended to leave it as `intergratedTerminal`
- **justMyCode**: This is boolean -  `true`or`false`. This will determine how in-depth the debugging is. So for example, in your code you import external packages and you want to also debug them during your debug session. Setting this setting as `false` will allow this to occur.

### Mini-Tutorial

Let's now go through a mini-tutorial of how to debug with Python. Take the follow script in the code-block below and put it into a new python script file (CTRL + N - Select Language: Python) and call it `debug_learn.py`

```python
### A script to sum three numbers together to get one value

def convertFloat(x):
    x = str(x)

    return x


def additionFunction(a, b, c):

    c = convertFloat(c)

    sum = a + b + c

    return sum


def main(a, b, c):

    value = additionFunction(a, b, c)

    return print(value)


main(1, 2, '3')

```

So, first thing you want to do is run this script. At the top right of the script you will see a 'Play' button. Click that and see the output in the terminal.

You will notice that you receive an error. More specifically a `TypeError`. Now the error in the code may seem obvious, and easy to fix, but let's pretend it's not for the sake of the tutorial. Let's set a **breakpoint** in the code prior to the error.

> **Breakpoint:** It is an intentional stopping or pausing point placed in a program, put in place for debugging purposes.

The error:

```console
Traceback (most recent call last):
  File "/home/calvin/Code/MarkdownFukes/debug_learn.py", line 24, in <module>
    main(1, 2, '3')
  File "/home/calvin/Code/MarkdownFukes/debug_learn.py", line 19, in main
    value = additionFunction(a, b, c)
  File "/home/calvin/Code/MarkdownFukes/debug_learn.py", line 12, in additionFunction
    sum = a + b + c
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

So, let's talk about reading this error. We can see the error is a `TypeError`. And that there is an issue that involves `int` and `str`. But where is it occuring? Well what we do is read the error backwards.

- At `sum = a + b + c` the error is occurring, which is is `line 12` in the `additionFunction()` function.
- Prior to the `sum` variable, it was called upon in `line 19` at `value = additionFunction(a, b, c)`
- Finally, all of this began at `line 24`, where `main(1, 2, '3')` is being executed.

So, the error is at `line 12`. Let's set a breakpoint there. To set a breakpoint, you need to click with your mouse just behind the number line and a red dot will appear, as seen in the image below.

![Imgur](https://i.imgur.com/jUTTmyn.png)

When you have placed the breakpoint, you are ready to run in debug mode!

![Imgur](https://i.imgur.com/hGY8OOe.png)

Click 'Debug Python File'.

Your sidebar will change and you should get a view similar to the image below:

![Imgur](https://i.imgur.com/YDsBppa.png)

Now in the sidear:

- **Variables**: We can see that we have ***3*** defined variables. `a: 1`, `b: 2` and `c: '3'`
- **Watch**: This will be empty for this tutorial. It is for advanced debugging so do not worry about it for now.
- **Call Stack**: This shows the outline of the subroutines. Basically, what was called upon to get to your current breakpoint. This can be a very powerful tool but again, it is for more advanced usage
- **Breakpoints**: This shows how many breakpoints you have, where they are and which ones are active. Addtionally, you can check the tick boxes for `Raised Exceptions` and `User Uncaught Exceptions` which allow for breakpoints to occur in places you didn't know about where errors were occuring. Also a fantastic tool.

So, we can see in our `Variables` that our `c` variable looks not right. It is a string and we are obviously expecting it to be defined as an int. But maybe that isn't obvious. Well, in the `debug console` you can check out the variables and interact with them.

![Imgur](https://i.imgur.com/pMRUBii.png)

We can even type in the code that hasn't been executed yet!

![Imgur](https://i.imgur.com/lMHnHKk.png)

Viola! The error we saw before but yet we are still in debug mode. And, as we know `c` is a string, we need to see what happens if it was defined as an integer.

![Imgur](https://i.imgur.com/4Ab5cGk.png)

It works! So the issue here is out `c` variable needs to be redefined as an integer. We can fix this issue two ways, either changing the code line to `sum = a + b + int(c)` or we can we could look back into the code and see that there is a function that isn't doing what we expect.
