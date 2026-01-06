## Variable Types

### Primative

Strings—

```lua
"Hello World!"
'Hello World!'
```

Numbers—

```lua
123456
-248
```

Booleans—

```lua
true
false
```

None—
```
none
```

### Complex

Lists—

```js
[65, true]
```

Bases—

```js
{name: 'Cyra', school: 'University of Rhode Island', online: true, age: 21}
```

## Special Variables

Special variables is a unique way to nest any variable type with an added 'kind'. For its purpose in Fugue, special variables are used primarily in terminal colors, such as `@red` or `@blue`, where the `print()` function that takes this variable is told what to do with the primitive number type contained, that being 'color'. In this way, it is a new way to tell your code to do things based on added context.

All special variables are preceded by an `@` symbol. If the `@` symbol is not included, it will return it's nested value.

```js
print(@lime, 'hello!'); ~ expected to print 'hello!' in lime color. ~
print(lime, 'hello!'); ~ expected to print '32 hello!' ~
```

## Conversions

To String—

```js
~ takes any value, returns string value ~
String(124)
String(true)
```

To Special—

```js
~ takes 'kind' as string, and 'value' ~
let lime = Special('color', 32);
print(@lime, 'this text is lime colored!'); 
```