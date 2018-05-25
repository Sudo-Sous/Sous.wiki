In Sous, as with Chef, variables must be defined within the "Ingredients" section.

```
<initial-value> [<measure-type>] [<descriptor>] <ingredient-name>
```

*Measure type is optional.*
##### Acceptable measures
```
g       |     kg       | pinch[es]      ;   dry measures (store numbers)
ml      |     l        | dash[es]       ;   liquid measures (store Strings)
cups[s] | teaspoons[s] | tablespoon[s]  ;   examples of either-or measures (store numbers)
```
- All ingredients without a measure type of listed in the top two rows automatically defaults to a number.
- The last row is simply a list of undefined, but realistic measures that one may use.


#### Example

```
1 pinch salt

```

The above will store an integer with a value of 1 inside of the `salt` variable.

As seen in a Python implementation
```
salt = 1
```