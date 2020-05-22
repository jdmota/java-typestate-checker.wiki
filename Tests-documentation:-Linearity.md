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

**Chain 2 reversed (with `setF()`)**

```java
// o1 -> o2 -> o3
Circular o1 = new Circular();
Circular o2 = new Circular();
Circular o3 = new Circular();
o2.setF(o3);
o1.setF(o2);
o1.finish();
```

**Chain 1 (with public `o.f`)**

```java
// o1 -> o2
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o2;
o1.finish();
```

**Chain 2 (with public `o.f`)**

```java
// o1 -> o2 -> o3
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
CircularField o3 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot access f on moved value)
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o2.f = o3;
o1.finish();
```

**Chain 2 reversed (with public `o.f`)**

```java
// o1 -> o2 -> o3
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
CircularField o3 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o2;
o1.finish();
```

**Cycle 1 (with `setF()`)**

```java
// o1 -> o1
Circular o1 = new Circular();
// :: error: (argument.type.incompatible)
o1.setF(o1);
o1.finish();
```

**Cycle 2 (with `setF()`)**

```java
// o1 -> o2 -> o1
Circular o1 = new Circular();
Circular o2 = new Circular();
o1.setF(o2);
// :: error: (Cannot call setF on moved value)
o2.setF(o1);
```

**Cycle 3 (with `setF()`)**

```java
// o1 -> o2 -> o3 -> o1
Circular o1 = new Circular();
Circular o2 = new Circular();
Circular o3 = new Circular();
o1.setF(o2);
// :: error: (Cannot call setF on moved value)
o2.setF(o3);
// :: error: (Cannot call setF on moved value)
o3.setF(o1);
```

**Cycle 3 reversed (with `setF()`)**

```java
// o1 -> o2 -> o3 -> o1
Circular o1 = new Circular();
Circular o2 = new Circular();
Circular o3 = new Circular();
o3.setF(o1);
o2.setF(o3);
// :: error: (Cannot call setF on moved value)
o1.setF(o2);
```

**Cycle 1 (with public `o.f`)**

```java
// o1 -> o1
CircularField o1 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o1;
// :: error: (Cannot call finish on moved value)
o1.finish();
```

**Cycle 2 (with public `o.f`)**

```java
// o1 -> o2 -> o1
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o2.f = o1;
```

**Cycle 3 (with public `o.f`)**

```java
// o1 -> o2 -> o3 -> o1
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
CircularField o3 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o3.f = o1;
```

**Cycle 3 reversed (with public `o.f`)**

```java
// o1 -> o2 -> o3 -> o1
CircularField o1 = new CircularField();
CircularField o2 = new CircularField();
CircularField o3 = new CircularField();
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o3.f = o1;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: CircularField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o1.f = o2;
```

TODO
