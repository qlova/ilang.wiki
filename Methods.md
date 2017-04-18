# Methods in i

The i programming language has a very different method style then other languages.  
Methods in i behave similarly to function overloading.

There are a set of builtin methods which can be overloaded depending on what type is passed.  
The methods in i are very powerful, they allow for custom casting, standardised use and consistency.

For example:
```lua
text()     --> ""
text("hi") --> "hi"
text(22)   --> "22"
```

Methods can be created for custom types too:
```go
type Custom {}
method text(Custom) "" {
    return "custom"
}
```
Calling text(Custom()) will return "custom".

## MetaMethods
i has a few meta methods which extend the functionality of your type.

### New
New Methods are used to initialise things in your type, it's good practise to include a new method if your type has any Custom type members.
```lua
type Weight { value }
method new(Weight) {
    value = 50
}

print(new(Weight).value) --> 50
```

### Run (Not Implemented)
```lua
type Runnable {}
method run(Runnable) {
    print("running runnable!")
}

var r = Runnable()
r() --> "running runnable"
```

## Future feature (Not implemented)
For methods with arguments, they may be supported in the future with the following syntax:
```
method Custom.print(""s) {
    print(s)
}

Custom().print("hello feature")
```