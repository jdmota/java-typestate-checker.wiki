## Very minimal example

```java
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
- How will the owner understand the state of the object?