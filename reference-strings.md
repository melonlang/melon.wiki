# strings

## formatted string (f-string)

formatted strings are inspired by python's f-strings, offer a convenient and more readable way to create dynamic strings by embedding variables, expressions, and formatting directly in text.

to use f-strings put `f` before a string. then anywhere in the string open curly braces `{}` and type any minecraft color, hex color code, or style. separate different formatting options with comma.

```go
print(f"{green, bold, italic}hello world!")
```

to embed variables or expressions you should type variable name, insert formatting options after a semi-colon. insert an `!` at the end to make formatting apply only to the variable / expression.

```go
x := 2
print(f"x is equal to {x; red, bold!}, x+2 is equal to {x + 2; red, bold}")
```

more complex text components:

## related

- [language reference](reference-home)
- [functions](reference-functions)
- [variables](reference-variables)
