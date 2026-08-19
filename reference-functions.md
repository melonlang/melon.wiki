# functions

## load function

when just writing commands outside any function those will go to the load function.

```go
time set day
```

## other functions

these commands will go to the load function in your namespace (`test:load`). to create your own function use the `func` keyword. call it tick to make it run every game-tick

```go
// test:make_day
func make_day() {
  time set day
}

// this is the tick function.
func tick() {
  execute as @a run effect give @s speed 1 100 true
}
```

## functions under directories

to create function under a specific directory, like `test:foo/bar` we could use one of the following methods

1. dots in filename, affects the single defined function

```go
func foo.bar() {
  time set day
}
```

2. `dir` block, affects code within the block

```go
dir foo {
  func bar() {
    time set day
  }
}
```

3. `dir` keyword, affects code below the keyword

```go
dir foo

func bar() {
  time set day
}
```

## macro function

macro functions in melon are a little different than in vanilla. you do not have to type $ at the beginning of the line, just use your macro straight up anywhere you want with `$(macro_name)`, but you also have to define the names of your macros in the function's arguments.

```go
func foo(x, y, z) {
  tp @s $(x) $(y) $(z)
}

foo(64, 64, 64) // tps the executor of the command to 64 64 64
```

## blocks

a block is like an anonymous function, can be assigned to a variable, or just used in code in order to use macros.

here's how you assign it to a variable. at first glance it may look like a regular function, but it will prove to be useful when creating your own librarires

```go
// assign to a variable
var foo block = () {
  say "bar"
}

foo() // this outputs "bar"
```

and here are other ways you could create and use blocks without assigning it to a variable. instead, the block will just execute immediately.

```go
var foo comp = {
  foo: "bar"
  bar: "baz"
}

func find_value_by_key() {
  var input str = @s::SelectedItem.tag.pages[0]

  block (input) {
    print(foo.$(input))
  }
}

func tick() {
  execute as @a[tag=foo] at @s run block () {
    say "for quick, simple tasks without dedicated functions."
  }
}

```

## function decorators

decorators are used to modify functions' behaviour. .... todo: this

## related

- [language reference](reference-home)
- [variables](reference-variables)
- [strings](reference-strings)
