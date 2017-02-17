All programmers should abide by the following guidelines to assure that code remains easily manageable and understood.

#### 1. All method names should be UpperCamelCase, and all variables should be in lowerCamelCase.
```
int myExampleVariable = 0
public int MyFunction(int myVariable)
```
#### 2. The first bracket of a new method or conditional should share a line with it's method or conditional's declaration.
```
public int MyFunction(int myVariable) {
    //Code to be written
}
```
#### 3. All functions must have accompanying Javadocs style comments placed directly above them. 
```
/**
* A function that does a thing.
* @param conditional The condition used for the function.
* @return true or false if the function does the thing.
*/
public boolean MyFunction(bool conditional) {
    //Do Something
}
```
#### 4. Code should be properly indented and all indents should be 4 spaces long.
```
  //This comment's indent is only 2 spaces long.
    //This comments indent is 4 spaces long.
```
#### 5. Keep inline comments to a minimum. Only use inline comments if the piece of code is extraordinarily complex or vague and requires an additional explanation. Try to keep a majority of method descriptions inside of the method's accompanying javadoc.
```
// A good use of commenting.
/**
* @param firstNum the first number to be added.
* @param secondNum the second number to be added.
* @return the sum of two integers.
*/
public int sum(int firstNum, int secondNum) {
    return a + b;
}
// A bad use of commenting.
public int sum(int a, int b) {
    return a + b; //returns the sum of a and b.
}
```
#### 6. Variable and function names should be both as succinct and descriptive as possible. Variable names should be as short as possible while still giving programmers as clear an idea of what the variable or function name is used for.

```
int playerMoveSpeed; // Good. Short enough and describes the usage of the variable in its name.
int moveSpeed; //Okay. Can be misleading in situations where different move speeds are in player.
int movsped; //Bad. Unnecesary abbreviation. Inconsistent. Much harder to remember and recall.
int ms; //Terrible. Gives no idea of the usage of the variable. Hard to remember.
int theVariableThatControlsHowFastThePlayerMoves; //Extremely bad. Is way too long and hard to remember. 
```
#### 7. Constants should be placed near at the top of the file and written as all capital letters. Spaces should be represented as underscores.
```
public const int CONSTANT_NUMBER = 10;
```
#### 8. File names should be written in UpperCamelCase and "import" or "using" statements should be located at the very top of the file before any class declarations.

```
using MyLibrary;
using My.Collections;

public class MyExampleScript : ClassBeingExtended {
    //Class stuff goes here.
}
```

#### 9. All places where brackets might be technically "optional" are non-optional. Always include brackets proceeding conditionals.

```
// Bad. Do not write this.
if(a == b)
    return a;

//Good. Write it like this.
if(a == b) { 
    return b;
}
```