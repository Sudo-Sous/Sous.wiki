In Sous, as with Chef, variables must be defined within the "Ingredients" section.

```
<initial-value> [<measure-type>] [(<descriptor>)] <ingredient-name>
```

*Measure type is optional.*
*Descriptor cannot be paired with a dry ingredient (number)*

##### Acceptable measures
```
g       |     kg       | pinch[es]      ;   dry measures (store numbers)
ml      |     l        | dash[es]       ;   liquid measures (store Strings)
cups[s] | teaspoons[s] | tablespoon[s]  ;   examples of either-or measures (store numbers)
```
- All ingredients without a measure type of listed in the top two rows automatically defaults to a String.
- The last row is simply a list of undefined, but realistic measures that one may use.


#### Example (Dry Ingredient)

```
1 pinch salt
100 g flour
```

As seen in a Python implementation
```python
salt = 1
flour = 100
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