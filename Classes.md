In Sous, there is only one class (recipe) per file. These classes may contain as many functions as desired.

## Recipe Title
All classes are defined via the recipe title.

1. Recipes titles must be present before all non-comment operations.
2. Titles must also describe the recipe and should be short.
3. Titles must be lower case.
4. Titles must match the file name.
5. It is best practice to include a direct reference to the operations of the program
       - However, it is not  a necessity.

#### Syntax
`recipe title.`

#### Example

`honey butter.`


## Importing Classes
Recipes can be imported using the `Fetch` keyword.

#### Importing from the same directory.
`Fetch the <recipe>.`

#### Importing from one directory up.
`Fetch the <recipe> from the counter.`

#### Importing from the pantry.
`Fetch the <recipe> from the pantry.`

## Full Example
```
soft butter.

Leave out for about an hour to soften

Soft Butter Prep.

Ingredients.
2 tablespoon butter

Add butter to 1st mixing bowl.
```

```
honey butter.

Honey Butter Prep.

Ingredients.
2 tablespoon honey
1 teaspoon vanilla

Fetch the soft butter from the counter. Prep Soft Butter. 
Add honey to 1st mixing bowl. Add vanilla to 1st mixing bowl.
Taste 1 scoop of the 1st mixing bowl.
```

```
$: sous honey_butter.sf
221
```