### Mini language

**Variables**

```js
let x = ...;
x = ...;
```

**Objects**

```js
let y = object {
  field1: ...,
  field2: ...,
};
```

**Functions**

```js
let fun1 = fun(obj, val) {
  obj.field1 = val;
};

// "obj.fun1(val)" maps to "fun1(obj, val)"
```

**Functions that refer to variables in outside closure**

```js
let y = ...;
let fun2 = fun(val) {
  y.field2 = val;
};

// The same as

let y = ...;
let fun2 = fun(y, val) {
  y.field2 = val;
}(y);
// This function will hold to "y" until it uses it
```

## Access Permissions

- `access(x, k)`: indicates that in that code location, local variable `x` has access to the object referred by it, with fraction `k`.
- `access(::x, k)`: indicates that in that code location, we have access to local variable `x`, with fraction `k`. This controls if the local variable can be overwritten making it refer to a different object. 
- `access(y.x, k)`: indicates that in that code location, the field `x` in object `y` has access to the object referred by it, with fraction `k`.
- `access(y::x, k)`: indicates that in that code location, we have access to the field `x` itself in object `y`, with fraction `k`. This controls if the field can be overwritten making it refer to a different object.

### Rules

**New object**

```
x := object {...}
{access[x -> 1]}
```

**Assignment**

```
{access[::x -> 1; ::y -> k1; x -> k2; y -> k3] && k1 > 0}
x := y
{access[::x -> 1; ::y -> k1; x -> k3; y -> 0; old(x) -> k2] && x == y}
```

Similiar to what is done in "A Type System for Borrowing Permissions". In section "Aliasing Fields / Consistent permission restore" it reads:

> [...] where x.f1 is unpacked and its permission read into y, an identifier i is associated with x.f1 and with y. Then in line 5, when x.f1 isunpacked again, x.f1 gets a fresh identifier i'. In line 6, when y goes out of scope, its identifier i does not match the identifier i' of the source location x.f1, so permission is not restored from y into the location. Thus the identifier mechanism approximates object identity at runtime; the approximation is conservative because each assignment is assumed to assign a different object reference, even if the same one is actually assigned twice.

**Use**

```
{access[x -> 1]}
x.mutableOperation();
```

```
{access[x -> k] && k > 0}
x.readOnlyOperation();
```

**Fraction transfer**

```
access[x -> k1, y -> k2] && x == y && k3 + k4 = k1 + k2
--------------------------------------------------------
access[x -> k3, y -> k4] && x == y
```

This is like the split and join rules, in the access permissions proposed in "Modular Typestate Checking of Aliased Objects", to allow substituting a set of linear resources with equivalent ones. Although I do not know if they have defined split/join rules for two references that point to the same object.

This is also like the `alias(x = y)` operation in "Consort: Context-and flow-sensitive ownership refinement types for imperative programs" that allows to "redistribute ownerships". Ideally, the "redistribution" will be automatic if we know that two references are aliases.

### Open questions

- Keep track of information about fields always ou introduce "pack/unpack" concept?
  - See "Modular Typestate Checking of Aliased Objects"
  - See "A Type System for Borrowing Permissions"
- How the access permissions on fields relates to the state of the object?
- How to avoid use of fractions? Do something like Chalice?

### Example 1

This example is similar to example a) of Figure 2 in "A Type System for Borrowing Permissions".

```
typestate Cell {
  NoItem = {
    void setItem(Item): OneItem
  }
  OneItem = {
    Item getItem(): OneItem,
    void removeItem(): NoItem
  }
}
```

```js
let getItem = fun(cell) {
  // pre: cell.item != null && access(cell.item, 1)
  return cell.item;
  // post: access(cell.item, 0) && access(ret, 1) && ret == cell.item
};

let setItem = fun(cell, item) {
  // pre: cell.item == null && access(item, 1)
  cell.item = item;
  // post: access(item, 0) && access(cell.item, 1) && cell.item == item
};

let cell = object {
  item: null,
};

// assert: cell.item == null
setItem(cell, object {...});
// assert: access(cell.item, 1) && cell.item != null

// ...

let item = getItem(cell); // Temporary borrow

// assert: access(cell.item, 0) && access(item, 1) && item == cell.item

doSomething(item);

// ...

// Here we need full permission again
// Since at the moment cell.item has 0 access, we check its aliases, and transfer their access fractions

// access(cell.item, 0) && access(item, 1) && item == cell.item
// becomes:
// access(cell.item, 1) && access(item, 0) && item == cell.item

// pre: cell.item != null && access(cell.item, 1)
let item2 = getItem(cell);
```

### Example 2

```js
let cell = object {
  field1: newItem(),
  field2: newItem(),
};

let client1 = fun(cell) {
  // pre: access(cell.field1, 1)
  return fun() {
    // pre: access(cell.field1, 1)
    cell.field1.doSomething();
    // post: access(cell.field1, 0)
  };
  // post: access(cell.field1, 0)
};

let client2 = fun(cell) {
  // pre: access(cell.field2, 1)
  return fun() {
    // pre: access(cell.field2, 1)
    cell.field1.doSomething();
    // post: access(cell.field2, 0)
  };
  // post: access(cell.field2, 0)
};

// assert: access(cell.field1, 1) && access(cell.field2, 1)

let run1 = client1(cell);
let run2 = client2(cell);

// assert: access(cell.field1, 0) && access(cell.field2, 0)

run1();

// assert: access(cell.field1, 1) && access(cell.field2, 0)

run2();

// assert: access(cell.field1, 1) && access(cell.field2, 1)
```

### Example 3

```js
let cell = object {
  field1: newItem(),
  field2: newItem(),
};

let client1 = fun(cell) {
  // pre: access(cell.field1, 1)
  return fun() {
    // pre: access(cell.field1, 1)
    cell.field1.doSomething();
    // post: access(cell.field1, 0)
  };
  // post: access(cell.field1, 0)
};

// assert: access(cell.field1, 1) && access(cell.field2, 1)

let run1 = client1(cell);

// assert: access(cell.field1, 0) && access(cell.field2, 1)

let run2 = client1(cell); // Should fail, we cannot meet pre-condition access(cell.field1, 1)
```