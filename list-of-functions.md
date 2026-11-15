this is also unfinished lol

here's a list of functions!  
if the compiles to is blank it means what it compiles to isn't important or you can find it in the base section.
# base
| fazfuckU     | compiles to |
| ---          | ---             |
| `x=y`          | `set(x,y)`        |
| `x=func(y)`    | `func(x,y)`        |
| `x=(y+z)`      | `math(x,+,y,z)` |
| `(x+y)`        | `math(x,+,x,y)` |
| `x=mathfunc(y,z)`        | `math(x,mathfunc,y,z)` |
# block functions
## if statements
```
if ⟨x = y⟩
{
    blah(1)
}
```
compiles to
```
section
{
    next_unless⟨x = y⟩
    blah(1)
}
```

```
if ⟨x = y⟩
{
    blah(1)
}
else
{
    blah(2)
}
```
compiles to
```
section
{
    next_unless⟨x = y⟩
    blah(1)
    end
}
connection
{
    blah(2)
}
```

```
if ⟨x = y⟩
{
    blah(1)
}
elif ⟨x = z⟩
{
    blah(2)
}
```
compiles to
```
section
{
    next_unless⟨x = y⟩
    blah(1)
    end
}
connection
{
    next_unless⟨x = z⟩
    blah(2)
}
```

```
if ⟨x = y⟩
{
    blah(1)
}
elif ⟨x = z⟩
{
    blah(2)
}
else
{
    blah(3)
}
```
compiles to
```
section
{
    next_unless⟨x = y⟩
    blah(1)
    end
}
connection
{
    next_unless⟨x = z⟩
    blah(2)
    end
}
connection
{
    blah(3)
}
```
# functions
| fazfuckU     | compiles to | what does it do
| ---          | ---    | --- |
| print(val)  |     | prints something somewhere |
| release      |      | ends the current program run |
| undef(var)   |     | undefines a global variable
| text=to_string(val) | | converts a value to a string |
| v=parse(text)  |     | uses the internal function for parsing text to get a value (eg. you can add # before a number and parse it to get the value as a number) |
| text=string_replace(sourcetext, old, new)  |     | replace every occurrence of old with new in the string |
| text=string_lower(sourcetext)  |     | converts text to lowercase |
| text=string_upper(sourcetext)  |     | converts text to uppercase |
| text=string_substring(sourcetext, start, length)  |     | gets a section of the string, starts at zero |
| text=string_substring(sourcetext, another sourcetext)  |     | combine |
| num=string_length(text)  |     | gets the length of a string |
| num=(text)  |     | prints something somewhere |
| print(text)  |     | prints something somewhere |

the function likely never looks exactly like this at any point in compilation but that doesn't matter that much