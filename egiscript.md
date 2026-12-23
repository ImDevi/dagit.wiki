<img width="536" height="187" alt="image" src="https://github.com/user-attachments/assets/252d1367-bfd6-4850-baa3-85c8167cce06" />

---

**egiscript** is the custom programming language used to program objects, sounds, scenes, interactions and more in the dagit game engine. This page goes over every command in egiscript and its syntax.

---

Drawing an object
---
To draw an object in egiscript, you must use the `draw` command with two arguments - the asset from the asset manager that you want to draw and the coordinates that you want to draw it at. Remember to always use the full name of the asset as displayed in the asset manager, including the file extension (e.g. "john.png"). The name of the asset must be wrapped in quotation marks and square brackets, while the coordinates must be wrapped in round brackets and separated by a comma.

The square brackets in egiscript syntax always represent the object that a command acts on, while round brackets represent an argument where a quoted string, numeral or variable can be used. A variable can also be used inside square brackets.
```
draw ["schwoo"] (0,0)
draw ["schwoo"] (var1,var2)
```
Each visual asset in the asset manager can only be drawn once per scene, meaning the `draw` command can be used to instantly move already drawn objects on the screen.


Controlling objects
---
Drawn objects can be controlled by commands such as **move**, **face**, **size**, **show**, **hide** or **layer**.

The `move` command allows you to move an object along the X or Y axis by a specific number of coordinate points. Setting the number to a positive on the Y axis moves the object up, a positive on the X axis moves it to the right, a negative on the Y axis moves it down, and a negative on the X axis moves it to the left. Round brackets are optional for numbers, however you must add them if you want to use a variable to get the number of coordinate points.
```
move ["schwoo"] x 12
move ["schwoo"] y -50
move ["schwoo"] y (myvariable)
```
The `face` command is used to make an object point in a given direction or towards another object. To make an object point in a specific direction, you provide a numerical angle without brackets. To make an object point towards another object, you provide the name of that object in round brackets and quotation marks. The direction an object is facing is strictly cosmetic, it does not affect the **move** command.
```
face ["schwoo"] -90
face ["schwoo"] ("moon")
```
The `size` command resizes an object to a given percentage of its original size. 100 is the default size. Values below 100 make the object smaller, while values above 100 make it larger. The size percentage must be inside round brackets.
```
size ["schwoo"] (100)
size ["schwoo"] (150)
```
The `show` and `hide` commands visually and functionally show and hide an object on the screen. The only argument for both of these commands is the object that is being hidden/shown.
```
show ["schwoo"]
hide ["schwoo"]
```
The `layer` command changes the z-index of an object (placing it on a set numerical layer relative to other objects). For the command to take effect, all objects involved must have a defined layer.
```
layer ["schwoo"] 3
```
Variables and lists
---
Variables and lists can be created by writing an assignment operator (equals sign) between the name of the variable or list on the left and the value on the right. Strings must be wrapped in quotation marks - unquoted text will be treated as one variable inside another. Numerical values should not be wrapped in quotation marks. When defining a list, its entries must be separated by commas and wrapped inside curly brackets. Names of lists and variables cannot contain dots, spaces or commas.
```
myvar = 13
myvar = "hello"
myvar = anothervar
```
```
mylist = {"entry1","entry2","entry3"}
mylist = {myvar1,myvar2}
```
The value of a numerical variable can be increased or decreased by placing an addition or subtraction symbol before the assignment operator.
```
myvar += 1
myvar -= 2
```
Numerical variables and list entries can calculate mathematical operations. The available operations are: addition (+), subtraction (-), multiplication (*), division (/) and exponentiation (^). Spaces are optional, but not recommended, as they may break the syntax in more complex operations. The values of individual variables or numbers can be rounded by prefixing them with a tilde when defining another variable.
```
myvar = 1+1
myvar = 34^2/18
newvar = ~myvar
newvar = ~myvar + ~myothervar
mylist = {~23.32984,12,50}
```
Variables and list entries can be used to extract symbols from strings or numerical values, combine them or combine individual symbols from them. To extract a symbol from a value, place square brackets immediately after the value, containing the index of the symbol to be extracted. Strings or individual symbols from them can be combined into one string using an addition operator (+). If a string is combined with a numerical value, the output will be undefined. Combining a numerical value with another numerical value will create addition. To combine the digits of multiple numbers, wrap each number in quotation marks to make it a string.
```
myvar = "word"[1]
myvar = "word"[1] + "hello"
myvar = var2[1] + 15
mylist = {"word"[1],"hello"[3]}
```
Variables and list entries can be used as random number generators. To make a variable or list pick a random number, place two or three dots with no spaces between two numbers that define the range.
```
myvar = 2..4
myvar = 4...10
mylist = {2..3,4}
```

Variables and lists can be used to collect mouse position, text input and the current date by setting their values to **gather values** - all start with two letters and a dot. `io.read` is used to collect the user's latest answer to an `ask` command. `td.year`, `td.month` and `td.day` are used to collect the current year, month and date respectively. `mp.mousex` and `mp.mousey` collect the X and Y coordinates of the player's mouse on the screen. `ls.LISTNAME` collects the number of entries in a previously created list.
```
var = io.read
date = td.year
mousepos = mp.mousex
length = ls.mylist
```
Entries can be added to, removed from and replaced inside lists using the `ls.add` and `ls.rem` commands. Both require two arguments - the name of the list that is being modified and the name or index of the entry to add or remove. The `ls.add` command also allows a third argument - the position of the entry to replace with a new entry. When removing an entry by its index, wrap the number in curly brackets. When removing an entry by its name, wrap it in round brackets. A variable can be used instead of a number or string in both instances.
```
ls.add ["mylist"] ("hello") 2
ls.add ["otherlist"] ("there")
ls.rem ["mylist"] ("hello")
ls.rem ["mylist"] {1}
```
Specific list entries can be called inside round or square brackets in the same way as variables. To call a list entry, use the name of the list and the index of the entry in curly brackets without spaces.
```
draw [mylist{1}] (mylist{2},mylist{3})
scene (list{5})
play [list{9}] (list{12})
```

Scenes
---
The `scene` command is used to change the scene. Its only argument is the name of the new scene. You can find the names of scenes in the scene manager in the bottom-left of the UI. A variable can also be used instead of the name.
```
scene ("scene1")
scene (var)
```
The backdrop (background) of a scene can be changed with the `backdrop` command. It has two arguments - the name of the scene and the name of the object to be used as the backdrop.
```
backdrop ["scene1"] ("bliss.jpg")
backdrop [var1] (var2)
```

Audio
---
The `play` command is used to play audio assets. It requires two arguments - the name of the asset and the volume wrapped in round brackets. 100 is the default volume. Values below 100 make the audio quieter, while values above 100 make it louder.
```
play ["sound.mp3"] (100)
play [myvar] (myvar2)
```

Displays
---
Visual text and number displays can be created with the `say` command. It requires two arguments - the object above which a speech box will appear and the message in the box. An additional argument can be added after the message - the number of seconds that the speech box should stay visible for. All of these arguments can be replaced with lists or variables. 
```
say ["schwoo"] ("hello!")
say [object] (myvar)
say ["schwoo"] (myvar) (3)
```
Speech boxes can be used to easily display variables or lists without having to import images. To create a variable display, draw an object off-screen and make it say the value of a chosen variable. To make it dynamic (and permanent), attach an [indefinite variable condition](#Conditions).
```
draw ["schwoo"] (-480,230)
myvar = "hello!"
forever = 1
ifv (forever) = 1
say ["schwoo"] (myvar)
```

Functions
---
Functions can be created using the `func` command with a function name suffixed with empty round brackets. All commands in the same block (until an empty line) below the line containing `func` will be treated as part of one function defined in that line. Function names cannot contain commas, dots or spaces. To invoke a function, use its name suffixed with empty round brackets with no spaces.

```
func create()
draw ["schwoo"] (0,0)
say ["schwoo"] "hello world" (2)
```

```
create()
```

Collecting input
---
Input from the player can be collected using the `ask` command, which creates a box where the player can type and submit input. This input can then be collected with a variable set to gather the value of `io.read`.
```
ask
answer = io.read
```

Conditions
---
Conditions are used to create condition blocks which execute commands if a specific condition is met and can execute a different set of commands if it is not met. Multiple conditions can be stacked on adjacent lines in one block, causing them to be treated as one - commands run only if all of them are met at the same time. A line containing `else` marks the boundary between the part of the block that executes when the condition is met, and the part that executes when it isn't. Multiple `else` blocks can be used below one condition or condition stack in the same block. `else` can either check for its own specific conditions or execute only if the primary condition/condition stack is not met. One `else` block can also contain a stack of alternate conditions.
```
ifv (var) = 1
say ["schwoo"] "the variable says 1"
else ifv (var) = 2
say ["schwoo"] "the variable says 2"
else ifv (var) = 3
say ["schwoo"] "the variable says 3"
```

To make a condition block run forever, add `while` at the beginning of the condition stack. To make a condition block check for the opposite of a condition, add `not` at the beginning of the condition stack. Both can be combined as either `not while` or `while not`.
```
while ifk "a"
ifv (gameRun) = 1
move ["schwoo"] x -10
else ifv (gameRun) = 0
stop
```
```
while not ift ("apple") ("bowl")
move ["apple"] y -5
else
stop
```

The `ifc` condition checks if an object is clicked. When combined with `while`, it checks if the player is holding their mouse down on an object. An additional argument can be added to check if the left or right mouse button is being used - `left` or `right` wrapped in round brackets.
```
ifc ["guy"]
say ["guy"] "clicked!"
```
```
while ifc ["guy"] (right)
say ["guy"] "you're holding RMB!"
```
The `ifv` condition compares two variables, or a variable and a number. The variables or numbers being compared have to be separated by a comparison symbol (=, >, <, >=, <=). Variables have to be wrapped in round brackets.
```
ifv (myvar) = 5
ifv 15 >= (myvar)
```
The `ift` condition checks if two objects are touching or if an object is touching the edge of the screen. Names of objects must be wrapped in round brackets and quotation marks. A variable can be used in place of an object. `edge` without brackets or quotation marks can be used instead to check if an object is touching the edge.
```
ift ("bowl") ("apple")
ift ("apple") edge
```
The `ifk` condition checks if the player has pressed a key on their keyboard. The name of the key has to be in quotation marks. The available keys are: 26 letter keys, numbers 0-9, `-`, `=`, `[`, `]`, `\`, `;`, `'`, `,`, `.`, `/`, `~`, shift, enter, tab, alt, space and arrow keys (`up`, `down`, `left`, `right`). The condition can also check for any key press if `any` is used as the target key. A variable can be used instead of a key name.
```
ifk ("a")
ifk (keyvar)
```
The `ifs` condition checks if an object is touching a specific color on another object or the backdrop. The arguments in `ifs` are the HEX code, which must be preceded by a hash, and the object. The HEX code does not require quotation marks because it is technically treated as a numerical value. Both the color and object can be replaced with variables.
```
ifs ["schwoo"] (#ff0000)
ifs [object] (color)
```
The `ifl` condition checks if a list contains an entry that matches a given value. The arguments in `ifl` are the name of the list and the value to search for. Both must be provided inside round brackets and quotation marks, and can be replaced with variables.
```
ifl ["mylist"] ("hello")
ifl [listvar] (myvar)
```
The `ifp` condition checks if an object is at a specific position on the grid. The arguments in `ifp` are the name of the object in quotation marks inside square brackets and the expected coordinates in round brackets, separated by a comma. The position and object can be replaced with variables.
```
ifp ["schwoo"] (0,0)
ifp [myobj] (var1,var2)
```

Flow control
---
Three commands are used to control execution flow - `start`, `stop`, and `wait`. The first two require no arguments - `start` restarts the game while its running, `stop` stops the game. `wait` requires one argument - the amount of seconds to freeze code execution for, wrapped in round brackets. The `ifc` condition is not affected by the `wait` command if it is not in the same block.
```
start
wait (2)
wait (0.3)
stop
```

Comments
---
Comments are created by prefixing lines with two dashes. They cannot be created inside lines already occupied by commands or arguments.
```
-- this is a comment
```