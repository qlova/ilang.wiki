```go
type Address {
    number
    ""street
    ""city
}
type Person {
    ""name
    number
    {}address //This will be inferred by the new method's assignment.
}

method new(Address) {
    street = "Unknown"
    city = "Unknown"
}

method new(Person) {
    name = "Unknown"
    number = 555555555
    address = new(Address)
}

//This method is required in order to print a person.
method text(Person) "" {
    return name
}

software {
    var p = new(Person)
    p.name = "Splizard"

    print(p) //--> "Splizard"
}
```

## Type Literals
```go
type Point { x, y }

var p = Point{2,3}
```