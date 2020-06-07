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

### Variables
```go
var a = 10
var b = 20
c = "Hello"
```

### Functions
```go
func add(a, b) {
    return a + b
}

func add2(a, b, &r) {
    r = a + b
}

func add3(a, b) = a + b

var add4 = (a, b) => a + b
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
    :m_name = name
    :say() => print('woof..' + :m_name)
}

class LoudDog(name) : Dog {
    ::(name)
    :say() => print('I\'m ' + :m_name + ', a loud dog')
}

```