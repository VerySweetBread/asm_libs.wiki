# std
## print
### `print.str`

Prints string to stdout

_Args:_ 
* **string** (address)


### `print.char`

Prints a single char

_Args:_
* **char** (byte)


### `print.int`

Prints integer

_Args:_
* **integer** (dword)


### `print.bin`

Prints binary

_Args:_
* **binary** (dword)


### `print.nl`

Prints new line


### `exit`

Safe exit from the program


# file
### `file.open`

_Args:_
* **filename** (address)

_Returns:_
* **file object** (address)

### `file.content`
_Args:_
* **file object** (address)

_Returns:_
* **content** (address)

### `file.close`
_Args:_
* **file object** (address)