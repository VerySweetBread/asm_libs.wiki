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
Open file
### `file.open`

_Args:_
* **filename** (address)

_Returns:_
* **file object** (address)

### `file.content`
Get content of file

_Args:_
* **file object** (address)

_Returns:_
* **content** (address)

### `file.close`
Close file

_Args:_
* **file object** (address)


# path
### `path.filename`
Returns basename of filename

_Args:_
* **filename** (address)

_Returns:_
* **content** (address)

# string
### `string.copy`

_Args:_
* **string** (address)
* **address** (address)

### `string.len`
Get length of string

_Args:_
* **string** (address)

_Returns:_
* **length** (dword)

### `string.parse_int`

_Args:_
* **integer** (dword)

_Returns:_
* **string** (address)


# network
### `network.get_ip`

_Args:_
* **hostname** (address)

_Returns:_
* **IP** (dword)

### `network.IP_to_str`

_Args:_
* **IP** (dword)

_Returns:_
* **string** (address)