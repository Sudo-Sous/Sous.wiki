In Sous, as with Chef, variables must be defined within the "Ingredients" section.

```
<initial-value> [<measure-type>] [(<descriptor>)] <ingredient-name>
```

*Measure type is optional.*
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
```

As seen in a Python implementation
```
salt = 1
```

#### Example (Liquid Ingredient)

```
1 ml (blue) food coloring
2 cup (green ) tea  <- Not best practice, but it is do-able
3 (large) eggs
```

As seen in a Python implementation
```
food_coloring = "blue"
tea = "green green"
eggs = "largelargelarge"
```