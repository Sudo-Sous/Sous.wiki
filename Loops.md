Loops indicated by the use of a verb followed by an ingredient. Acceptable verbs are as follows:
- Whisk
- Chop
- Blend
- Beat
- Cream
- Grate

*The verb used doesn't matter. They are simply for the purpose of immersion. Please note though that they are still considered keywords.*

## For-loops

For loops iterate over the contents of the [nth] bowl.

#### Basic for-loop
```
<Verb> the [nth] mixing bowl
```

#### For-loop with internal commands
```
<Verb> the [nth] mixing bowl. Then, <instruction A>. Then, <instruction B>. Then, ....
```

As seen in a python implementation:
```python
for ingredient in mixing_bowl[n]:
    instruction A
    instruction B
    ...
```
## While-loops

While-loops decrement the value stored within the ingredient.

#### Basic while-loop
```
<Verb> the <ingredient> until done.
```

#### While-loop with internal commands
```
<Verb> the <ingredient> until done. During, <instruction A> and <instruction B> and ....
```

As seen in a python implementation:
```python
while ingredient > 0:
    instruction A
    instruction B
    ...
```