The following examples test if the new implementation of Mungo currently enforces linearity, specially in some corner cases dealing with field access and assignment.

The examples make use of some dummy objects: `Circular` and `CircularField`.

- `Circular`: Objects of this class have a private field `f`, which can be set with the use of the `setF` method. To ensure completion, there is also a `finish` method which transits the state to `end`.
- `CircularField`: Objects of this class also have a field `f` but, this field is public.

TODO