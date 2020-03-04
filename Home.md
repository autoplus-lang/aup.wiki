Welcome to the aup wiki!

> TODO

### Comments

```autoit
; Original comment style
```

```go
// Single-line comments - C style
/*
   Multi-line
   comments
*/
```

### Functions
```go
func add(a, b) {
    return a + b
}

func add2(a, b, &r) {
    r = a + b
}

var add3(a, b) => a + b
```

### Branches
```lua
if true then doSomething()

if false {
   doTask1()
   doTask2()
} else {
   doTask3()
}
```

```go
switch (x)
|  y -> print(4)
|  z -> print(5)
```

### Classes
```js
class Dog(name) {
    :name = name
    :say => print('woof..' + :name)
}

class LoudDog(name) : Dog {
    ::(name)
    :say => print('I\'m ' + :name + ', a loud dog')
}

```