## Roadmap

- Version 1.0
    - "Equal" to Mungo (Glasgow implementation + SCP paper)
    - With linear use enforcement, with protocol completeness and without null pointer exceptions
        - References: Aalborg Haskell implementation + new tech report
    - With examples to argue for correctness
    - README for version 1
        - With link to repository of examples
    - Report
        - With the three points above
        - Explain decisions made
        - Point to future work, justifying this new implementation
    - Comparision table
        - Code that gets parsed
        - Features
    - Contact Mungo developers
        - Issues found:
            - Flow issues
            - Crashes found in some code examples
            - It seems `@mungo.lib.Typestate("CProtocol")` is not recognized
        - Meaning of some errors: [linearity-checking](https://github.com/jdmota/abcd-mungo/tree/jdmota/examples/comparison/linearity-checking)
- Version 2.0
    - Finer ownership control than linearity
- Version 3.0
    - Collections with typestate control of its values
    - Generics support

## TODO's

### General

- Update this README with further information
- Create more tests
    - With cases we check
    - With cases we do not check
    - And compare with Haskell version and previous Mungo version
- Document tests per version
    - Latex
    - Code and output
- Review other todo's in the code
- One page explaining why I used Kotlin (features used)

#### Corners cases to fix in later versions

- If an object is moved to a method which we do not have the code for, we are not ensuring protocol compliance nor completion.
- We are not detecting moves of objects inside other objects (to variables or different closures)
- We are not enforcing protocol completeness for objects inside other objects
- We are not detecting moves to its own method
- Examples:
  - On collections:
    - It is possible to create an alias by getting an object from a collection and leaving it there
    - Objects inside collections may not have their protocol completed
  - On objects inside other objects where the first does NOT have protocol:
    - Moves of `wrapper.object` or `Wrapper.this.object` break linearity
    - Uses of `wrapper.object` or `Wrapper.this.object` inside different closure break linearity
    - Calls of `wrapper.getObject()` or `Wrapper.this.getObject()` inside different closure break linearity
    - Overrides like `wrapper.object = foo;` where the previous value is not ensured to have its protocol completed
  - `use(::getIterator)`
    - There is an implicit move here
  - `object.use(object)`
    - This breaks linearly and allows an object to move its own protocol
    - Conceptually the same as `use(object, object)`, where the first argument is the `this`
    - If we mark the first `object` as moved, then how can one use the protocol?
        - Example: with `iterator.next()` (like `next(iterator)`), we do not actually want to "move" `iterator`...
    - Wait for next version where borrowing concept is introduced?
        - The first `object` would be borrowed. The second `object` would error because it was a second borrow.
  - `wrapper.getObject().use(wrapper.getObject())`
    - This problem gets detected IFF `wrapper` has protocol, thanks to class analysis (see `JavaIteratorWrapper7` example)
    - Whatever is in the `return` statement of `getObject` will get "moved", so calling `getObject` again is an error since `MovedType` is not compatible with the return type
- How Rust handles similar examples: [playground example](https://play.rust-lang.org/?version=stable&mode=debug&edition=2018&gist=ec6688ff3bb3853e2af14d5afe21b28e)
- Possible solutions to some of these:
  1. Only allow objects with protocol to hold other objects with protocol AND:
      - Disallow public field access OR
      - Consider public field access like a method call (part of the protocol)
  2. Think of closures as objects with protocol (that forces its use) and that store references to other objects

### Version 2.0

- [ ] Fix corner cases from version 1.0
    - [x] Improve analysis of classes without protocol ([ace740](https://github.com/jdmota/abcd-mungo/commit/ace740b69577bff1f237fbf101e12947ef3a7698))
    - [x] Apply all possible types to generics and return types of methods which code we do not own ([b33f7d](https://github.com/jdmota/abcd-mungo/commit/b33f7dea4b5f4180ff27e232a9fbf6a69219093d))
    - [x] Error if object with protocol is moved to a method/field which code we do not own ([6f0360](https://github.com/jdmota/abcd-mungo/commit/6f03603aca59fa01239c6aba3b21b8ab1fc0c6c7))
    - [ ] Other corner cases
- [ ] Relax linear use of objects with protocol
    - [ ] Implement some type of ownership/borrowing system like Rust?
    - [ ] Check that if an object is moved to a different closure, that object is used to completion
    - [ ] Only owned objects can have its protocol completed unless the owner is in scope
        - For example, iterating over a collection and completing the protocol of its elements would be allowed if we could update the collection's type information indicating that it is holding to "ended" objects

### Version 3.0

- [ ] Collections support
- [ ] Generics support

## Proposals from thesis plan

- [x] Replacing the mungo.lib.Boolean enumeration with the standard boolean
    - Done in v1. Out of the box with Checker.
- [x] Improving of flow analysis around loops and switch statements
    - Done in v1. Out of the box with Checker and [3204d2](https://github.com/jdmota/abcd-mungo/commit/3204d201eea3bc34c17abfa68ec21ec44b16aa11).
- [x] Recognition of decisions made with if statements
    - Done in v1. Commit [3204d2](https://github.com/jdmota/abcd-mungo/commit/3204d201eea3bc34c17abfa68ec21ec44b16aa11).
- [ ] Ability to associate protocol definitions with already present classes or interfaces
- [ ] Adding support for droppable objects
- [ ] Generics
- [ ] Collections support
    - Done in part: if a method is available in all states, its call is allowed.
    - This allows one to check the current state of an object.
- [ ] Adding support for state transitions depending on method arguments

### Other features

- [ ] Inference. To avoid too much need for annotations.
- [ ] Understand that exceptions and `System.exit(1);` will interrupt execution, and leave objects without completion
- [ ] Support state change depending on exceptions
- [ ] Inheritance? Protocols in interfaces?
    - What if a class has a protocol, and implements an interface with a protocol as well?
    - Test if a protocol is a subtype of other protocol? How so?
    - What happens if we cast an object with protocol to `Object`? How to ensure its completeness? And casting back to its original class?
    - Disallow casting of ended, moved, null...
- [ ] Memory leak detector
    - Make sure collections do not hold onto "ended" objects for too long
    - Warn if an object may be dropped (i.e. is in a state with `drop: end`) but it is being held onto

