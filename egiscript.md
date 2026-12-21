<img width="536" height="187" alt="image" src="https://github.com/user-attachments/assets/252d1367-bfd6-4850-baa3-85c8167cce06" />

---

**egiscript** is the custom programming language used to program objects, sounds, scenes, interactions and more in the dagit game engine. This page goes over every command in egiscript and its syntax.

---

Drawing an object
---
To draw an object in egiscript, you must use the **draw** command with two arguments - the asset from the asset manager that you want to draw and the coordinates that you want to draw it at. Remember to always use the full name of the asset as displayed in the asset manager, including the file extension (e.g. "john.png"). The name of the asset must be wrapped in quotation marks and square brackets, while the coordinates must be wrapped in round brackets and separated by a comma.

The square brackets in egiscript syntax always represent the object that a command acts on, while round brackets represent an argument where a quoted string, numeral or variable can be used. A variable can also be used inside square brackets.
```
draw ["schwoo"] (0,0)
draw ["schwoo"] (var1,var2)
```
Each visual asset in the asset manager can only be drawn once per scene.


Controlling objects
---
Drawn objects can be controlled by commands such as **move**, **face**, **size**, **show**, **hide** or **layer**.

The **move** command allows you to move an object along the X or Y axis by a specific number of coordinate points. Setting the number to a positive on the Y axis moves the object up, a positive on the X axis moves it to the right, a negative on the Y axis moves it down, and a negative on the X axis moves it to the left. Round brackets are optional for numbers, however you must add them if you want to use a variable to get the number of coordinate points.
```
move ["schwoo"] x 12
move ["schwoo"] y -50
move ["schwoo"] y (myvariable)
```
The **face** command is used to make an object point in a given direction or towards another object. To make an object point in a specific direction, you provide a numerical angle without brackets. To make an object point towards another object, you provide the name of that object in round brackets and quotation marks. The direction an object is facing is strictly cosmetic, it does not affect the **move** command.
```
face ["schwoo"] -90
face ["schwoo"] ("moon")
```
The **size** command resizes an object to a given percentage of its original size. "100" is the default size. Values below 100 make the object smaller, while values above 100 make it larger. The size percentage must be inside round brackets.
```
size ["schwoo"] (100)
size ["schwoo"] (150)
```
The **show** and **hide** commands visually and functionally show and hide an object on the screen. The only argument for both of these commands is the object that is being hidden/shown.
```
show ["schwoo"]
hide ["schwoo"]
```
The **layer** command changes the z-index of an object (placing it on a set numerical layer relative to other objects). For the command to take effect, all objects involved must have a defined layer.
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

WIP: list operations (remove, add, replace commands), collecting mouse coordinates (+ related), 

Scenes
---

Audio
---

Displays
---

Collecting input
---

Functions
---

Conditions
---

Flow control
---

Comments
---
