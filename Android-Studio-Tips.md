
## Alt + Ins within a class to auto add Constructor and Getters/Setters

1. While within a class, place caret in the class, and press `alt` + `ins`.

2. Afterwards select whether Constructor or Getters/Setters

3. Follow menu prompts


# See parameters for class constructor or method

`Cntl + P` while in the parenthesis

* note will need to adjust this in settings if using vim intellij plugin, I mapped this to `Cntl + Alt + R`


# Goto last change

- control shift backsapce


* I prefer to add the vim method `g` + `;` for this which is much faster to type


# Search all files

Shift + Shift then search

this will also allow you to search for files using their camel-case abrrev:

CoordinatorMainActivity.java, can be searched by doing `Shift Shift` + `cma`


# Remove unused imports

`Cntl + Option + O` in Mac
`Cntl + Alt + O` in Windows/Linux

automatically remove unused imports

# Live Templates

These are fast ways to fill out common calls in Android:


typing `Toast` + `Tab` will create a toast template, where you can tab through to enter the specifics

`fori` + `Tab` creates a for loop 
`fore` + `Tab` creates a for each loop 

if you have a list created (say it's named mList) then:

`mList.for` + `Tab` will create a loop through the list

likewise if you have an array then:

`mArray.fori` + `Tab` will create a loop through that list


# Create local variable 

`Cntl + alt + V`

# Create class level variable

`Cntl + alt + F`
