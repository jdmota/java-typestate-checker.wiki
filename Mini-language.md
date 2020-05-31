**Variables**

```
let x = ...;
x = ...;
```

**Objects**

```
let y = object {
  field1: ...;
  field2: ...;
};
```

**Functions**

```
let fun1 = fun (obj, val) {
  obj.field1 = val;
};

// "obj.fun1(val)" maps to "fun1(obj, val)"
```

**Functions that refer to variables in outside closure**

```
let y = ...;
let fun2 = fun (val) {
  y.field2 = val;
};

// The same as

let y = ...;
let fun2 = fun (y, val) {
  y.field2 = val;
}(y);
// This function will hold to "y" until it uses it
```