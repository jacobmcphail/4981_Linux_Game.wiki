
# Implementation Guide

## Initialization and Classes
- Defaults for class members should be initialized in the constructor
- Use member initializers over assignment as much as possible
- Abstract classes should declare all the methods required for members the child will inherit
- Public members indicate a design flaw and should not be accessed directly
- When a public member is accessed directly, it removes helpful abstractions that prevent issues when the internal structure of the class is modified 
- For an example of simple getters and setters see [this.](https://github.com/bcit-datacomm/4981_Linux_Game/wiki/Implementation-Guide/#getters-and-setters)

### Pointer usage
- Use smart pointers and references whenever possible. 
- When a class needs an object as a member, prefer composition.
- When composition is not possible, prefer non-const reference.
- **Raw pointers to objects are rarely the best design.**
- Prefer `unique_ptr` over `shared_ptr`. Shared pointers have overhead from reference counting, and can cause issues with scoping leaving objects alive longer than required.

#### Raw memory management through new/malloc/calloc/realloc is unacceptable, no exceptions.

### Class headers
- Constructor and destructor should be the first two methods listed.

- Use of the Delete and Default keyword are recommended for both constructors and destructors when applicable.
 - e.g. `virtual ~Thing() {};` should become `virtual ~Thing() = default;`
 - e.g. `Thing(Thing&&) = delete;` to explicitly delete move constructor
- It is better to not list a destructor or define it as default, than to define it as an empty method.

#### Use of const by default is required

- Use const for parameters, variables, members, and function prototypes.

```
void DoMath(const float& fl) const {
    const float& other = GetAnotherFloat();
    std::cout << (fl + other) << "\n";
}
```

```
class Stuff {
public:
    void DoMath(const float& fl) const;
    float GetAnotherFloat() const;
private:
    const float funnyStuff;
};
```

- Constexpr is preferred, but due to issues with branching and non-trivial destructors, they are usually infeasible for most methods.

- All class-wide and global constants should be defined as static constexpr.
If constexpr is not possible e.g. having a constant vector - then define static const or const.

- Use of auto is preferred when possible.
Examples of where auto can be placed:

```
const auto& thing = getThing();
```

```
for (const auto& elem : myVector) {
    //Do stuff
}
```

```
constexpr auto genOffset = [](const auto a, const auto b){return 98 - (15 * a) + b;};
```

```
class Thing {
public:
    auto getThing() const {return thing;} //Can be tricky to use outside of headers

private:
    Thing thing;
};
```

### Getters and Setters
- Definitions of simple <sup>1</sup> ctors, dtors, getters, and setters should be defined inside header for clarity.
 - If a simple<sup>1</sup> method is not implemented in the header, consider declaring it inline.

1: Use your best judgement on what is considered simple, if in doubt, it's not simple.

```
class Example {
public:
    Example() : mystuff(3) { finishEverything(); };
    virtual ~Example() = default;
    auto getMyStuff() { return mystuff; };
    void setMyStuff(const int& newStuff) { mystuff = newStuff; };

private:
    int mystuff;
};
```

## Data Structures:

- Prefer std::array over raw C-style arrays - std::array has iterators and is compatible with standard library methods.
- Use std::vector over std::list
- Prefer std::unordered_map over std::map - EXCEPT when the map needs to be iterated over.

- Store objects inside containers instead of pointers to said objects.
e.g. `std::vector<Thing>` rather than `std::vector<Thing *>`

## While Running Tests
Liberal use of asserts is strongly encouraged.
Asserts evaluate a condition, and if it is false, will crash the program.
Incredibly useful to test assumptions in code.

```
void doStuff(int foo) {
    assert(foo >= 0); //Program will crash if foo is negative, instead of affecting further code and potentially causing bugs
    std::cout << foo << "\n";
}
```

Note: Do not worry about performance, asserts are removed when compiling with NDEBUG defined.
Our makefile defines this macro in a release build, so asserts will only run in debug mode.

Asserts should not perform actions that have side effects.
This is due to the issue above, where they get removed in a release build.

```
assert(methodThatChangesGameState() == 0);//BAD
```

```
int ret = methodThatChangesGameState();
assert(ret == 0);//GOOD
```
## Pointers

-Use nullptr over NULL as NULL can be ambiguously defined.
e.g. `int *p = nullptr` vs `int *p = NULL`;

#### Do not dereference the `this` pointer. It is messy to see, serves no benefit, and if required due to errors, is an indication of scoping issues.

```
this->doThing(); //BAD
doThing(); //GOOD
```

## Misc Concepts

- When possible, apply the DRY concept: Don't Repeat Yourself

```
//BAD - the complicatedMethod() method is repeatedly called when it is not necessary
for (;;) {
    int x = complicatedMethod();
    int y = complicatedMethod() + 1;
    int z = complicatedMethod() + x * 2 + 7;
}
```

```
//GOOD
for (;;) {
    int x = complicatedMethod();
    int y = x + 1;
    int z = x + x + 7;
}
```

- Only make repeated calls as above when the value has changed and the original variable has not been updated.
- While a simple call such as a getter will almost always be optimized out it is usually better to make the optimization explicit.
```
for (;;) {
    int x = getX();
    changeX();
    x = getX(); //This is perfectly fine
}
```


- Prefer C++ threads over pthreads. C++ has a decent threading library that does not require manual memory allocation or manual mutex unlocking.

- Do not return pointers or references to local variables. The compiler will likely complain, but do not rely on it.

```
int *getMyPointer() {
    int x = 3;
    return &x; //BAD
}
```

or

```
int& getReference() {
    int x = 3;
    return x; //BAD
}
```

- Do not use std::endl as it flushes the buffer as well as printing a newline. This makes it much slower than simply printing a newline char

## Casts

- Prefer C++ casts over C-style casts as they are more explicit and prevent unintended casting issues
 - static_cast: The simplest cast. It tells the program to trust you that this can be converted, and will perform no runtime checks. Usually the best choice.
 - dynamic_cast: Used for polymorphic casts like casting a child into a parent or vice-versa.
 - reinterpret_cast: *DANGEROUS* It reinterprets the memory, which can cause instability or segfaults. You wouldn't want the middle 8 bits of an int, would you?
 - const_cast: Removes const or volatile. Bad idea 99% of the time, better to restructure than const_cast

