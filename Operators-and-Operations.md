Please note that operations must occur between variables of the same type.

## Addition
*keyword: Add*
```
Add <ingredient> to the [nth] mixing bowl.
```

## Subtraction
*keyword: Remove*
```
Remove <ingredient> from the [nth] mixing bowl.
```

## Multiplication
*keyword: Combine*
```
Combine <ingredient> into the [nth] mixing bowl.
```

## Division
*keyword: Divide*
```
Divide <ingredient> into the [nth] mixing bowl.
```

## Push
*keyword: Put*
```
Put <ingredient> into the [nth] mixing bowl.
```
- This will place the ingredient on top of the [nth] mixing bowl stack.

## Pop
*keyword: Decant*
```
Skim the [nth] mixing bowl.
```
- Pops the ingredient on top of the [nth] mixing bowl stack.
- Stores the value of the ingredient in a variable dubbed `skimmings`

## Assignment
```
Fold the skimmings into the [nth] mixing bowl.
```
- Replaces the value of the ingredient on top of the [nth] mixing bowl stack with the value of `skimmings`

## Rotate Left

## Rotate Right

## Printing
*keyword: Taste*
- This will print out the value stored within the ingredient.

### Printing one ingredient
```
Taste the <ingredient>.
```

### Printing a value within a mixing bowl
```
Taste [xth] scoop(s) of the [nth] mixing bowl
```

### Printing with concatentation
```
Taste the <ingredient A> with the <ingredient B>.
```

The above is the same as the following in python
```python
>>> print(ingredient_A + ingredient_B)
```