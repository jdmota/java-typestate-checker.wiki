The following examples test if the new implementation of Mungo currently enforces linearity, specially in some corner cases dealing with objects holding references to other objects and potentially producing a circular reference. All these examples are available here: [tests/linearity](https://github.com/jdmota/abcd-mungo/tree/jdmota-v2/tests/linearity).

The examples make use of some dummy objects:

- `ObjWithPrivField`: Objects of this class have a private field `f`, which stores a reference to another `ObjWithPrivField` object. To ensure completion, there is a `finish` method which transits the state to `end`. Examples using this object, assign to the field directly, which is possible if the methods which create and use these objects, are declared in the `ObjWithPrivField` class itself.

```java
public class ObjWithPrivField {
  private @MungoNullable ObjWithPrivField f = null;

  public void finish() {
    if (f != null) f.finish();
  }
}
```

- `ObjWithPubField`: Objects of this class are similar to instances of `ObjWithPrivField` except the `f` field is public.

```java
public class ObjWithPubField {
  public @MungoNullable ObjWithPubField f = null;

  public void finish() {
    if (f != null) f.finish();
  }
}
```

- `ObjWithSetter`: Objects of this class are similar to instances of `ObjWithPrivField` except the `f` field is only set by the use of the `setF` method.

```java
public class ObjWithSetter {
  private @MungoNullable ObjWithSetter f = null;

  public void setF(ObjWithSetter f) {
    this.f = f;
  }

  public void finish() {
    if (f != null) f.finish();
  }
}
```

The following code examples make use of objects from the class `ObjWithPrivField`.

```
// o1 -> o2
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
o1.f = o2;
o1.finish();
```

```
// o1 -> o2 -> o3
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
ObjWithPrivField o3 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot access f on moved value)
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o2.f = o3;
o1.finish();
```

```
// o1 -> o2 -> o3
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
ObjWithPrivField o3 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o1.f = o2;
o1.finish();
```

```
// o1 -> o1
ObjWithPrivField o1 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o1.f = o1;
// :: error: (Cannot call finish on moved value)
o1.finish();
```

```
// o1 -> o2 -> o1
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o2.f = o1;
```

```
// o1 -> o2 -> o3 -> o1
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
ObjWithPrivField o3 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o1.f = o2;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o3.f = o1;
```

```
// o1 -> o2 -> o3 -> o1
ObjWithPrivField o1 = new ObjWithPrivField();
ObjWithPrivField o2 = new ObjWithPrivField();
ObjWithPrivField o3 = new ObjWithPrivField();
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o3.f = o1;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
o2.f = o3;
// :: error: (Cannot override because object has not ended its protocol. Type: ObjWithPrivField{Start} | Ended | Moved | Null)
// :: error: (Cannot access f on moved value)
o1.f = o2;
```

The following code examples make use of objects from the class `ObjWithPubField`.

TODO

The following code examples make use of objects from the class `ObjWithSetter`.

TODO
