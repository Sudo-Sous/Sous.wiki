In Sous, as with Chef, variables must be defined within the "Ingredients" section.

```
<initial-value> [<measure-type>] [(<descriptor>)] <ingredient-name>
```

*Measure type is optional.*
*Descriptor cannot be paired with a dry ingredient (number)*

##### Acceptable measures
```
g             |     kg     |   pinch[es]      ;   dry measures (store numbers)
ml            |     l      |   dash[es]       ;   liquid measures (store Strings)
tablespoon[s] |   cup[s]   |   teaspoon[s]    ;   examples of either-or measures
```
- All ingredients without a measure type will automatically default to a String.
- For the last row, use of `heaping` or `level` indicates a dry ingredient.


#### Example (Dry Ingredient)

```
1 pinch salt
100 g flour
1 heaping cup sugar
2 level teaspoons corn starch
```

As seen in a Python implementation
```python
salt = 1
flour = 100
sugar = 1
corn_starch = 2
```

#### Example (Liquid Ingredient)

```
1 ml (blue) food coloring
2 cup (green ) tea  <- Not best practice, but it is do-able
3 (large) eggs
1 green onion
onion
```

As seen in a Python implementation
```python
food_coloring = "blue"
tea = "green green"
eggs = "largelargelarge"
green_onion = "1"
onion = None
```

#### 