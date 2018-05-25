Sous is built upon the base Chef syntax with some changes and additions.

## Comments
1. Non-inline comments do not end with a period.
2. All lines present before the `recipe title` are considered comments.
3. All lines between the `recipe title` and first `<Function Name> Prep.` are considered comments.

### Inline Comments
1. Inline comments are initialized with `As an aside,`
2. Inline comments cannot be present in the ingredient list.

#### Example
```
This is the first comment

honey butter.

This is the second comment

Honey Butter Prep.

Ingredients.
2 tablespoon butter
2 tablespoon honey
1 teaspoon vanilla

Taste the butter. As an aside, this is also a comment.
```

```
Output: 2
```