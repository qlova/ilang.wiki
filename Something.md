Something is the dynamic type in the i programming language.  
Any value can be assigned to Something.
```go
    var something = {}
    something = 4
    print(something) //-> "number"
```
In order to retrieve the original value, you need to index something with the type you are expecting, for example:
```go
    print(something.number) //-> 4
```