# String
It is a sequence of characters that contains `''`, `""`, `[[]]`

Example: 
```lua
a = 'string'
b = "double"
c = [[very long string]]

function onCreate()
     debugPrint(a) -- prints string
end
```

# Tables
A table is used to store multiple values

They can also create a dictionary, remember to separate them with `,`

Example of a Table:
```lua
table1 = {'Psych', 'Engine'}
table2 = {2, 3, 9}
table3 = {121, 'number'}

function onCreate()
     debugPrint(table1[1]..table1[2]) -- prints PsychEngine
end
```

Example of a Table Dictionary:
```lua
tableLibrary = {
     red = 'ff0000', -- don't forget ',' <-- this
     blue = '00ff00',
     green = '0000ff' -- don't add ',' at the end
}

function onCreate()
     debugPrint(tableLibrary.red) -- prints 'ff0000'
end
```

# Globals and Locals Variable
- `Global Variable` - They are accessible anywhere
- `Local Variable` - They are accessible anywhere but only on the block where it’s declared

Example of a Local String:
```lua
fish = 'love' -- global
function onCreate()
     local fish = 'hate' -- local
     local thingy = 'lol'
     debugPrint(fish) -- will print the local one  
end

function onCreatePost()
     debugPrint(thingy) -- won't print
     debugPrint(fish) -- will print the global one
end
```

Example of a Local Table:
```lua
function onCreate()
     setProperty('health', random[2]) -- wont work cuz it's above
end

local random = {1, 0.4, 1.9} -- dont put this inside of function 
function onCreatePost()
     setProperty('health', random[3]) -- will work cuz it's below
end
```

# Operators
An operator is a symbol that tells the interpreter to perform specific mathematical or logical manipulations

### Arithmetic Operators
- `+` - it **plus** the operands.     
- `-` - it **subtract** the operands. 
- `*` - it **multiply** the operands. 
- `/` - it **divides** the operands.  
- `^` - it **power** the operands.    

### Relational Operators
- `==` - it checks if it is **equal** to the operands.
- `~=` - it checks if it is **not equal** to the operands.
- `>` - it checks if it is **greater** than to the operands.
- `<` - it checks if it is **lesser** than to the operands.
- `>=` - it checks if it is **greater** or **equal** than to the operands.
- `<=` - it checks if it is **lesser** or **equal** than to the operands.

### Logical Operators
- `and` - if both the **operands are non zero** then condition becomes true.
- `or` - if any of the **two operands is non zero** then condition becomes true.
- `not` - use to reverses the logical state of its operand. If a **condition is true** then Logical NOT operator will make false.

### Misc Operators
- `..` - used to **connect** operands.
- `#` - will **return the length** of a string or table.
