The following examples test if the new implementation of Mungo currently enforces linearity, specially in some corner cases dealing with field access and assignment. All these examples are available here: [tests/linearity](https://github.com/jdmota/abcd-mungo/tree/jdmota-v2/tests/linearity).

The examples make use of some dummy objects: `Circular` and `CircularField`.

- `Circular`: Objects of this class have a private field `f`, which stores a reference to another `Circular` object, and can be set with the use of the `setF` method. To ensure completion, there is also a `finish` method which transits the state to `end`.
- `CircularField`: Objects of this class are similar to instances of `Circular`, they have a field `f`, which stores a reference to another `CircularField`, and a `finish` method, but do not include the `setF` method and the field is public.

**Chain 1 (with `setF()`)**

```java
// o1 -> o2
Circular o1 = new Circular();
Circular o2 = new Circular();
o1.setF(o2);
o1.finish();
```

**Chain 2 (with `setF()`)**

```java
// o1 -> o2 -> o3
Circular o1 = new Circular();
Circular o2 = new Circular();
Circular o3 = new Circular();
o1.setF(o2);
// :: error: (Cannot call setF on moved value)
o2.setF(o3);
o1.finish();
```

**Chain 3 (with `setF()`)**

```java
// o1 -> o2 -> o3
Circular o1 = new Circular();
Circular o2 = new Circular();
Circular o3 = new Circular();
o2.setF(o3);
o1.setF(o2);
o1.finish();
```

TODO
