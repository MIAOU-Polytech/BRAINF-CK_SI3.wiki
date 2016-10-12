# Javadoc
## Where to use and what to put in
### Class, Interface, Enum
Required, just before the declaration.

Contains at least:
* the class description
* an `@author` tag
Optionally, only if relevant:
* its internal workings if relevant

### Methods
Required, just before the method declaration.

Contains at least:
* a short description
* `@param` tag for each param
* `@return` if the return value is not null
* `@throws` if the function may throws exceptions (checked and unchecked if relevant)
Optionally, only if relevant:
* a detailed description
* internal working

### Fields
Required just before every class fields, even private one.

Contains:
* a short description

### Files
Not required.

## Overall formatting

### Comments block
* Use Javadoc-formatted comments everywhere except inside the methods themselves.
* Class description and tags are separated by an empty line.

### `@param` tag
May use tabulations for alignment purposes.

### `@author` tag
Should contain the name of the author of the class and every contributor, each one with a separated `@author` tag.

Formatting fixes or smaller cleanups cannot qualify the author of these changes as a contributor to the class.
