we're gonna be making a thing with input and loop o' while, so put in a `print("spell ICUP")` and we're GOING
# user input
user input is different per runner but for the included console runner you can use `console_getline()`. this function sets a variable so you have to store the answer in a variable:
```
input = console_getline("spell: ")
```
yeah
# while loop
the while loop works like the if statement but loops wohaoh  
we need to check if the input is not ICUP so we do this:  
```
while ⟨input ≠ "ICUP"⟩
{
}
```
yes that is the not equals symbol instead of !=

now for the stuff that goes inside. we need to tell them that they were wrong and to let them try again.
```
while ⟨input ≠ "ICUP"⟩
{
	print("WRONG.")
	input = console_getline("spell: ")
}
```
# ending
ilsadhfajsghisfgjkdshgcfhbghfdjghjkdhgjkdh
```
print("spell ICUP")
input = console_getline("spell: ")
while ⟨input ≠ "ICUP"⟩
{
	print("WRONG.")
	input = console_getline("spell: ")
}
print("you did it!")
release
```

now you can compile and run to see if you can spell ICUP