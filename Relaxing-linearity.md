## Read-only operations

- Allow read-only operations iff
    - Operation is available on all methods
    - Operation is side-effect free
- What about conflicts in a multi-threaded context?
    - The operation might be free from side-effects but it might depend on fields which could be changed by another thread.
    - Force the use of `synchronized`?

## Borrowable concept

### Very minimal example

```
typestate OneItemCell {
  NoItem = {
    void setItem(Item): OneItem
  }
  OneItem = {
    Item getItem(): OneItem,
    void removeItem(): NoItem
  }
}
```

```java
public class OneItemCell {
  private @MungoNullable Item item = null;
  public @MungoBorrow(final="state3") Item getItem() {
    return this.item;
  }
  public Item setItem(Item item) {
    this.item = item;
  }
  public Item removeItem() {
    Item item = this.item;
    this.item = null;
    return item;
  }
}
```

```java
OneItemCell c = new OneItemCell();
c.setItem(new Item());
// ...
Item item = c.getItem(); // Temporary borrow
// c becomes "frozen"
item.doSomething();
// ...
// item should be left in the "state3" state
```

- How to ensure a borrowed object, is "returned" to its owner?
  - Do something similar to Rust
- How will the owner perceive the state of the object?
  - The state of the object might change...

### Collection iteration example

```java
List<Item> list = new LinkedList<>();
// ... add items ...
for (Item item : list) {
  item.doSomething();
}
```

## Access permissions

Inspired on:

> Access permissions systematically capture different patterns of aliasing. A permission tracks (a) how a reference is allowed to read and/or modify the referenced object, (b) how the object might be accessed through other references, and (c) what is currently known about the object’s typestate. *Bierhoff, K., & Aldrich, J. (2007). Modular typestate checking of aliased objects.*

Every type information is composed of:
- Basic type information (if it is an object with protocol, without protocol, null, primitive value, etc...)
- Currently known states
- Permissions on what is possible to be done on the object
  - Read
  - Write
  - Any operation that leaves the object in the same state
- How the object might be accessed through other references
  - This information affects what can be done on the object and when state information gets outdated.
  - If an object is aliased or not.
  - If an object is only referenced within a single-thread context or available between threads.
    - If an object can be referenced from another thread, it is probably only safe to call `synchronized` methods.
    - If an object can be referenced from another thread, we cannot refine the known states after a call (except through some type of synchronization), since some other thread might change the object immediately after.
  - If an object is only referenced within a synchronous context or asynchronous.

| Information | Purpose |
| ------------| --------|
| Basic type information | Controls compatibility between data types |
| Currently known states | Informs the possible states in the present |
| Permissions | Limits what is safe to be done |
| How the object might be accessed through other references | Informs what kind of assumptions can be made |