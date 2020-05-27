## Read-only operations

- Allow read-only operations iff
    - Operation is available on all methods
    - Operation is side-effect free
- What about conflicts in a multi-threaded context?
    - The operation might be free from side-effects but it might depend on fields which could be changed by another thread.
    - Force the use of `synchronized`?

## Borrowable concept

### Very minimal example

```java
// Think of this as a collection that stores at most one item
public class Wrapper {
  private @MungoNullable Item item = null;
  public Item getItem() {
    return this.item;
  }
  public Item setItem(Item item) {
    this.item = item;
  }
}
```

```java
Wrapper w = new Wrapper();
w.setItem(new Item());
// ...
Item item = w.getItem();
item.doSomething(); // Temporary borrow
// ...
Item item2 = w.getItem();
item2.doSomethingElse(); // Another temporary borrow
```

- How to ensure a borrowed object, is "returned" to its owner?
  - Do something similar to Rust
- How will the owner perceive the state of the object?
  - The state of the object might change...