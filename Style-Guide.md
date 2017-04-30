# Code Style

## File Extensions
---
- for c++ source files use the extension .cpp
- for c source files use the extension .c
- for c++ header files as well as c header files use .h
    note: this is to maintain backwards consistancy with c as some c++ headers may be used in c
- All source and header files should have a newline at the end of the file
    This is mostly for compatibility reasons

## Variable naming
---
- All variables should be named using camelCase.
- Hungarian notation is strictly forbidden ex. btnSelect, boolIsPlaced, etc...
- Private variables should not include an underscore such as `size_t currentVal_` or `int _prime` this is
from C style scoping before there were objects to denote private and as such it isn't needed when objects have actual private tags
- Reference types should be declared as `Marine& m` as opposed to `Marine &m`
- Pointer types should be declared as `Marine *m` as opposed to `Marine* m`
- At no pointer should pointers or references be declared as `Marine * m`

## Objects and Structs
---
- start with a capital letter
- descending visibility ie public then protected then private
- visibility same level as the struct or class keyword

```
struct Bla {
public:
    Bla(int xVal = 5);
    
    ~Bla();
    
    void thing();
    //protected: would go here if needed
private:
    int x;  //dont do 
            //int x = 5;
            //here it goes in the ctor
}
```
implementation file
```
Bla::Bla(int xVal):x(xVal){
    printf("some thing was made");
}
```


## Braces and Indenting
---
- space between if and first parentheses
- space after last parentheses and opening brace
- brace on the same line as the if
- same goes for all other flow control
- else encapsulated by a brace on either side on the same line with spaces either side

### Dont use tabs ever period. Use 4 spaces!
all major IDEs support pressing tab but writing 4 spaces

If for some reason you have found that there are tabs in you're code and you need to replace a lot of them here
is a quick replacement. 

Run this in the root of the repo 
**
```
find src/ -type f -exec sed -i 's/\t/    /g' {} +
```
**

    
```
if (stuff == otherStuff) {
    doStuff();
} else {
    dont();
}
```

- the elements inside of for loops must be spaced as follows

```
for (int i = 0; i < 10; ++i) {
    doStuff();
}
```

- the cases in switch statements follow the same increase in indentation levels as other braces
- breaks go on the same level as the code inside the case
- switches must have it stated that a fall through is intentional

```
switch (i) {
    case 5:
        stuff();
        break;
    case 6:
        otherStuff();
        break;
    case 7:
        moreStuff();
        //intentional fall through
    default:
        thing();
        break;
}
```

## Line Limit
---
- the soft max line limit is 100 characters while the hard max is at 115 characters
    -if your line goes to 105 and is annoying to break into multiple lines then thats ok
    -if its easy to make multi lines break it up
- for very large or unclear parameter list breakups you can have the closing parentheses on a new line
- where it is clear where the parameter list ends the closing parentheses should be on the final line
- for function parameter lists you do **NOT** need to line up space for space with the first argument
- the indent level is two indentation levels(2 x 4spaces) which is one more than the level of
the code inside the function

```
//very simple function with lots of args
void foobar(int someIntForSomeReason,
        struct serveraddr_in *listenSocketTCP, 
        Style whoKnowsWhatAStyleIsDoingHere, 
        int abc, 
        int def, 
        int hig) {
    //note that the args are one level further indented than the code

//a large function param list with multiple teirs(unlikely to happen)
std::swap(
    vectorTable[
    (startCoords.first * OUTER_BOARD_SIZE) 
        + startCoords.second + (col * OUTER_BOARD_SIZE) + row]
    ,
    vectorTable[
    count + (startCoords.first * OUTER_BOARD_SIZE) 
        + startCoords.second + (col * OUTER_BOARD_SIZE) + row]
);

//a smaller function param list
//split into logical groupings
plugBoard = Arrays.stream(keyValue[1].split("#"))
    .map(pair -> pair.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.toList()))
    .collect(Collectors.toList());
```

## Comments
---
**EY: addition made on Mar 17th:**
- Block style comments with author, date, and description of the function are now required 
``` 
    /**
     * Date: Mar. 17, 2017
     * Author: Bob Foo Bar
     * Function Interface: void insertCharacter(Character &character)
     * Description: 
     * Adds a character to the character map. 
     */
```


- quick notes saying what you did can be single line comments

```
    //my quick note
```

- for documentation use double * multi line comments

``` 
    /**
     *Some Documentation
     */
```

- single line comments go before the statement they are about

```
    //this checks if thing is true
    if (thing) {
        ...
```

- the exception to the single line comments is for switches. switches should have clear enough cases that this 
    is not needed but in the event that a case does need commenting comment on the case line
- switches must have it stated that a fall through is intentional

````
    switch(getchar()){
        case 'x'://for some reason i needed to state here
            break;
        case 7:
            moreStuff();
            //intentional fall through
        default:
            thing();
            break;
    }
```
