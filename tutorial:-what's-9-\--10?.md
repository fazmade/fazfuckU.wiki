WELCOME today i will show you math n shit and a bunch of other stuff so get your fzfk text file ready and let's a go!
# (global) variables & math
to define a new variable, we just have to set its value. when an undefined variable gets set, it will automatically get defined.  
we will start with the variables `a` and `b`:
```
a = 9
b = 10
```
now we have variables!

to preform basic math, you can put the equation in parenthesis. here we set `answer` to `a + b`:
```
answer = (a + b)
```

variables can obviously be used as parameters in functions, so you can add `print(answer)` to see the result of the equation.

# control flow & logic

now our program shall looks like this:
```
print("what's 9 + 10?")
a = 9
b = 10
answer = (a + b)
print(answer)
```
_(i added the print at the top for fun)_

but now we need to check if the answer is correct! to do this we obviously use an `if` statement.  
if fazfuckU, logical operations are handled using ⟨angle brackets⟩, because it looks cool and makes compiling easier.  
to check if `answer` is equal to 19, we put in an if statement with that logical condition:
```
if ⟨answer = 19⟩
```
now there needs to be something that gets done if it is true. the if statement is a block function, so we have to add curly brackets below it to section off the code that we only want to run if it's true.
```
if ⟨answer = 19⟩
{
}
```
but what do happen if the answer is correect? well, u not stupid. opposite of stupid is smart. so u smart.
```
if ⟨answer = 19⟩
{
	print("u smart!")
}
```
but what if answer incorrect? then we should add an else. you just put it after the end of the if block.
```
...
}
else
{
	print("u stupid!")
}
```

# finishing aff
don't forget to add the `release` function at the end!  
now our program is complemet and should look like this:
```
print("what's 9 + 10?")
a = 9
b = 10
answer = (a + b)
print(answer)
if ⟨answer = 19⟩
{
	print("u smart!")
}
else
{
	print("u stupid!")
}
release
```

now we can compile the program and run it.  
you should see that u are smart if you have done it correctly! yippee!