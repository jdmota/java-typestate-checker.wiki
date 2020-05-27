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
typestate OneItemCollection {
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
public class OneItemCollection {
  private @MungoNullable Item item = null;
  public Item getItem() {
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
OneItemCollection c = new OneItemCollection();
c.setItem(new Item());
// ...
Item item = c.getItem();
item.doSomething(); // Temporary borrow
// ...
// What is now the type of c.item?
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