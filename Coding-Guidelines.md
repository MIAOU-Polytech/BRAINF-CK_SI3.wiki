# Javadoc
## Where to use and what to put in
### Classes, Interfaces, Enums
Required, just before the declaration.

Contains at least:
* the class description
* an `@author` tag, first name followed by the last name, both with only the initials as capital letters

Optionally, only if relevant:
* its internal workings if relevant

Example:

    /** 
     * MyClass does a class thing.
     * Important thing about its implementation.
     *
     * @author Some Programmer
     */
    class MyClass {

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

Example:

    	/** 
    	 * Does something useful.
    	 * Uses this and that to do stuff.
    	 *
    	 * @param mc		some parameter
    	 * @param myClass	some other parameter
    	 * @return true if it successfully did something
    	 * @throws SomeException if there was some issue
    	 */
    	boolean myFunc(MyClass mc, MyClass myClass) throws SomeException {

### Fields
Required just before every class fields, even private one.

Contains:
* a short description

Example:

    	/** 
    	 * MyClass used to do something.
    	 */
    	private MyClass mc;

### Files
Not required.

## Overall formatting

### Comments block
* Use Javadoc-formatted comments everywhere except inside the methods themselves.
* Class description and tags are separated by an empty line.
* Asterisk characters should be aligned using a single space.

### `@param` tag
May use tabulations for alignment purposes.

### `@author` tag
Should contain the name of the author of the class and every contributor, each one with a separated `@author` tag.

Formatting fixes or smaller cleanups cannot qualify the author of these changes as a contributor to the class.

# Source code formatting
## Whitespaces
### Conditional blocks
In `if`, `for`, `while` blocks, a space should be put before the condition's parenthesis.

Example:

    if (false) {
    for (Stuff s: stuff) {
    while (true) {

### Indentation
* Every new scopes should be on a further level of indentation
* Indentation is done using tabulations exclusively

## Newlines
### Conditions
If the condition is too long (at the estimation of the coder) it may be split into multiple lines before the logical operator and on the outermost ones if possible.

### Inside methods
An empty line should be added after each block if there is a following instruction or another block.

An empty line should be added between instructions if they are not closely related.

An empty line should not be added just after opening or just before closing one.

Example:

    if (false) {
    	doStuff();
    	doSimilarStuff();
    
    	doUnrelatedStuff();
    } else {
        doSomethingElse();
    }
    
    while (true) {
    	doOtherStuff();
    }

## Curly braces
Opening curly brace should be put on the same line as the declaration with a space in-between.

Closing braces should be aligned with the begining of the declaration.

# Naming
## Variables
Use lower camelCase.
## Method
Use lower camelCase.
## Class, Enum, Interface
Use upper CamelCase.
## Packages
All lowercase, use plural when the package describes the type of classes it aggregates.