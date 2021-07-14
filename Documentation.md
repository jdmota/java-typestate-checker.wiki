# Documentation

## Table of contents

- [Protocols](#protocols)
- [@Typestate annotation](#typestate-annotation)
- [Linearity and anytime methods](#linearity-and-anytime-methods)
- [@Requires annotation](#requires-annotation)
- [@Ensures annotation](#ensures-annotation)
- [@State annotation](#state-annotation)
- [Nullness checking](#nullness-checking)
- [Protocol completion](#protocol-completion)
- [Droppable states](#droppable-states)
- [Subtyping](#subtyping)
- [Casts](#casts)
- [Protocols for third-party libraries](#protocols-for-third-party-libraries)
- [Non-linear mode](#non-linear-mode)

## Protocols

This tool requires that protocol specifications be associated with each Java class if one
desires to check the behavior of instances of those classes. Protocol specifications are
written in text files usually with the “.protocol” extension. Since these protocols resemble
finite-state machines, they declare the states and the available transitions between those.
Each specification must follow the following grammar. Note that id is a meta-variable
ranging over values of the set of all the valid Java identifiers.

```
Select := id | id "." Select
Package := "package" Select ";"
Import := "import" "static"? Select ("." "*")? ";"
Destination := Select | State | DecisionState
Decision := id ":" ( id | State )
DecisionState := "<" Decision ( "," Decision )* ">"
Arguments := "(" Select ( "," Select )* ")"
Method := Select id Arguments ":" Destination
Methods := Method ( "," Method )*
State := "{" Methods ( "," "drop" ":" "end" )? "}"
NamedState := id "=" State
Protocol := "typestate" id "{" NamedState* "}"
Start := Package? Import* Protocol
```

Protocols may start with a package statement and zero or more import statements. Just like in Java classes, these statements indicate to which package the protocol belongs and which classes it wants to import. This is important for the resolution of Java types used in the protocol.

Following that, the keyword *typestate* must be used, followed by the name of the protocol. The name is used only for presentation purposes when reporting errors and does not need to match the file name. After the name, between curly brackets, zero or more named states may be declared. No state may be called *end*. The *end* state is the final state which is always implicit in the protocols and allows for no method calls. The initial state in the protocol is the first declared. If no state is declared, end is simultaneously the first and final state.

For each state, a set of methods which are allowed on that state may be declared. Each method in the protocol is composed by a return type, a list between parentheses of the types of the parameters separated by commas, and the state to which the method transits to in that given state. The destination state may be a name of another declared state, an anonymous state (i.e. a state declaration starting and ending with curly brackets), or a decision state. Each decision state is composed of pairs. For each pair, the first component is the name of a value from an enumeration or a boolean literal, depending on if the method returns an enumeration or a boolean value. The second component indicates to which state the method transits to depending on the return value of the method call, which may be the name of a state or an anonymous state.

Additionally, each state may optionally include a *droppable* transition. This is a special transition that happens implicitly when an object is no longer used, which moves the object's state to the final state. This feature will be further explained later.

```java
typestate Iterator {
  HasNext = {
    boolean hasNext(): <true: Next, false: end>
  }
  Next = {
    boolean hasNext(): <true: Next, false: end>,
    Object next(): HasNext
  }
}
```

In this example is presented a protocol for a Java iterator. This protocol has two declared states, HasNext and Next and the implicit end state. In the HasNext state, only the hasNext method is available to be called (line 3). In the Next state, both hasNext and next methods are available (lines 6 and 7). When the hasNext method is called, and if it returns true, the iterator transits to the Next state. If the method returns false, the iterator transits to the end state. When the next is called, the iterator transits to the HasNext state.

## @Typestate annotation

To associate a protocol with a Java class, the `@Typestate` annotation should be placed on top of the class declaration. The annotation accepts one string argument which is the path, relative to the class file, to the protocol file. The `.protocol` extension may be omitted.

```java
@Typestate("Iterator.protocol")
public class Iterator { ... } 
```

```java
@Typestate("Iterator")
public class Iterator { ... } 
```

With the protocol associated with the class, the type-checker will ensure that instances of that class follow the respective protocol.

```java
Iterator it = new Iterator();
while (it.hasNext()) {
    it.next();
}
```

## Linearity and anytime methods

By default, the tool ensures that objects with protocol are used linearly, this implies that there is only one reference that can be used to call methods on an object to change its state. If some methods are declared as "anytime methods", with the `@Anytime` annotation, then these can be called even in aliased references. But to preserve soundness, these "anytime methods" cannot modify the fields of that object and cannot change the states of objects referenced by those fields.

By default, the methods of a class without protocol are all considered “anytime methods” even if no `@Anytime` annotation is present on them. To counter this, one can use the `@NotAnytime` annotation. If a class has no protocol and a method is not "anytime", then in general that method can never be called. This is useful if one wants to extend this class and make this method part of the protocol of the subclass. Note that "anytime methods" remain "anytime methods" in subclasses. Subtyping is further explained later.

## @Requires annotation

This annotation may be used in the parameters of method declarations to indicate in which states the object pointed by the parameter is expected to be in. If this annotation is not used, the type-checker assumes that the parameter receives an aliased reference (thus, only "anytime methods" may be called). The annotation expects a string argument or an array
of strings with the names of the required states.

```java
void readFile(@Requires("Open") File file) {
  file.read();
  file.close();
}
```

## @Ensures annotation

This annotation may be used in the parameters of method declarations to indicate in which states the object pointed by the parameter is left in after the method call. The annotation expects a string argument or an array of strings with the names of the states. If one uses the `@Requires` annotation without the `@Ensures` annotation in a parameter, then that method either needs to complete the protocol or pass that responsibility on. Parameters that use the `@Ensures` annotation need to be **final**.

```java
void readFile(@Requires("Open") @Ensures("Read") final File file) {
  file.read();
}
```

## @State annotation

This annotation may be used in the return types of method declarations. It is similar to the `@Ensures` annotation in that it indicates the states in which an object is in after the method call but instead of referring to an object passed in a parameter, it refers to the object returned by the method. If this annotation is not used, the type-checker assumes that the returned reference is aliased. The annotation expects a string argument or an array of strings with the names of states.

```java
@State("Open") File newFile() {
  File file = new File();
  file.open();
  return file;
} 
```

```java
@State("Open") File newFile(@Requires("Init") File file) {
  file.open();
  return file;
} 
```

## Nullness checking

Null pointer errors are very common in Java. Because of this, it is crucial for the typechecker to be able to detect these errors before runtime. For every object type used in a program, the type-checker assumes the type is not nullable (contrary to the default type system of Java). If one desires that a type be nullable, one can use the `@Nullable` annotation. The annotation may be used before any type, in variable declarations, in field declarations, in parameter declarations and in return types of methods. Nevertheless, the `@Nullable` annotation is not necessary in variable declarations nor in field declarations, assuming the field is initialized in the constructor and assuming it remains non-null.

The type-checker then ensures that no operations that could raise a null pointer error are performed. Additionally, the type-checker is able to refine the type of nullable values when a comparison with `null` is made in if statements or in the conditions of loops.

```java
@Nullable @State("Open") File tryOpening() {
  File file = new File();
  return file.open() ? file : null;
}

void main1() {
  File file = tryOpening();
  file.read(); // Error
  file.close();
}

void main2() {
  File file = tryOpening();
  if (file != null) {
    file.read(); // OK
    file.close();
  }
}
```

## Protocol completion

When working with objects whose use is expected to follow a protocol, it is important not only to ensure that method calls are performed in valid sequences, but that objects are used to completion (i.e. until they reach the final state). This ensures that the implementation is correct by preventing method calls from being forgotten and by freeing resources that are no longer necessary. For example, this can be used to ensure that the close method on a socket is called after the socket is no longer in use.

```java
typestate Socket {
  NotConnected = {
    void connect(): Connected
  }
  Connected = {
    void send(String): Connected,
    void close(): end
  }
} 
```

```java
Socket s = new Socket();
s.connect();
s.send("Hello World!"); // Error: protocol did not complete
```

```java
Socket s = new Socket();
s.connect();
s.send("Hello World!");
s.close(); // OK
```

## Droppable states

There are cases where protocol completion is not strictly necessary. To support this kind of scenario, protocol specifications support a special kind of transition. This transition represents the *dropping* of an object and transits it to the *end* state. It happens implicitly when an object is no longer used. This is similar to how the *drop* method is automatically called in Rust when an object goes out of scope. One key feature of this special transition is that it does not need to be defined in all states. This allows one to indicate in which states the object may be *dropped*. States that do not include this transition are states where the object cannot be *dropped*.

```java
typestate Iterator {
  HasNext = {
    boolean hasNext(): <true: Next, false: end>,
    drop: end
  }
  Next = {
    boolean hasNext(): <true: Next, false: end>,
    Object next(): HasNext,
    drop: end
  }
}
```

In this example is defined a protocol for an iterator which may be *dropped* in any state. That is specified by the `drop: end` transition defined in the HasNext and Next states. This means that one may stop using the iterator if it is either in the HasNext state or in the Next state.

## Subtyping

The tool also has support for subtyping. This means that you may have a class with a protocol that extends another class with another protocol and the tool will ensure that the first protocol is a subtype of the second protocol.

One can also create a class with protocol that extends a class without protocol. In the class without protocol, all the methods are "anytime" by default and need to remain "anytime methods" in the subclass. Then in the subclass, one can add new methods and restrict their use by only allowing them in certain states.

If a class extends another class with protocol, but does not include a `@Typestate` annotation, the subclass assumes by default the same protocol of its superclass.

## Casts

With support for subtyping, casts need to be handled. In Java, up and down-casts may occur explicitly and up-casts may occur implicitly when assigning to local variables or fields, passing objects to parameters or returning objects. Up and down casting isare only allowed between initial states or final `end` states, otherwise JATYC will not compile your programs.

To showcase this, consider the following examples and classes with their protocols:

```java
typestate A {
  Init = {
    void m1(): StateA
  }
  StateA = {
    void m2(): end
  }
}
```

```java
typestate B {
  Init = {
    void m1(): StateB
  }
  StateB = {
    void m2(): end
  }
}
```


```java
@Typestate("A")
class A {
  void m1() {}
  void m2() {}
}
```

```java
@Typestate("B")
class B extends A {…}
```

When passing a typestate-endowed object to a method call, 3 possibilities may occur:

- The method requires an object of the same class and in the method signature there is an `@Requires` annotation with the state in which the object must be when it is passed.

```java
public static void main() {
  A a = new B(); // Up-cast allowed because the object is in the initial state
  a.m1();
  playA(a);
}

public static void playA(@Requires("StateA") A a) {...}
```

- The method requires an object of a superclass. Since an implicit up-cast is performed, one has to provide the `@Requires` annotation with the initial/end state (and the object to be up-casted must be in the initial/end state). Below you can find an example:

```java
public static void main() {
  B b = new B();
  playA(b); // Up-cast allowed because the object is in the initial state
}

public static void playA(@Requires("Init") A a) {...}
```

- If the method has no `@Requires` annotation, it expects an aliased reference. You can turn a linear reference into a shared (aliased) reference by assigning it to a different variable which will get the linear reference, while the old one becomes shared. The reason why one cannot just pass a linear reference to a parameter without `@Requires` annotation is that one would not be able to finish the protocol. In this example one must, at first, put the object `b` into another variable `a` and then pass `b` to the method. Below you can find an example:

```java
public static void main() {
  B b = new B();
  A a = b; // b becomes shared
  a.m1();
  playA(b);
}

public static void playA(A a) {...}
```

## Protocols for third-party libraries

Since classes belonging to those third-party libraries might not be associated with protocol specifications, the tool allows one to associate protocol files with classes or interfaces in a configuration file.

The content of this configuration file follows the same syntax of `.properties` files, commonly used in the Java community. Each line in the file is a mapping from a key to a value. In this instance, the key is the full qualified name of a class or interface and the value is the path (relative to the configuration file) of the protocol file.

```
java.util.Iterator=Iterator.protocol
```

The tool also supports *stub files* ([a feature already present in the Checker Framework](https://checkerframework.org/manual/#stub)). A *stub file* is Java source code that omits method bodies and allows one to write annotations for a library when the code is not available to be edited.

```java
package java.util;

public interface List<E> {
  @State("HasNext") Iterator<E> iterator();
} 
```

In this example is shown the content of a *stub file* which provides an annotation for the iterator method in the List interface of the standard Java library. With the use of the `@State` annotation, we inform the type-checker that the returned iterator is a linear reference in the HasNext state.

## Non-linear mode

In this mode, objects may be aliased. This is possible thanks to a language of assertions and an inference algorithm. This mode is highly experimental, including several limitations, and may not provide the same guarantees that the linear mode is able to provide. To use it, refer back to the [installation instructions](https://github.com/jdmota/java-typestate-checker#installation). To know how it works, please take a look at [this thesis](https://github.com/jdmota/java-typestate-checker/blob/master/docs/msc-thesis.pdf).
