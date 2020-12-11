# TODO

- Make more examples for testing the language of assertions
- Inference algorithm should take into account transitions depending on return values of calls
- Objects with no protocol may store objects with protocol, which means that they should also be used in a linear way
- Assignments on parameters with @Ensures should not be allowed
- When invalidating, assign Unknown
- Review all TODO comments in the code
- Refactor the code and bring the two versions together

# Old notes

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
  - `use(wrapper::getObject)`
    - There is an implicit move here
  - `use(iterator::next)`
    - State might change without we noticing it
  - `object.use(object)` or `wrapper.getObject().use(wrapper.getObject())`
    - This breaks linearly and allows an object to move its own protocol
  - `new Wrapper(object)`
    - Moves in constructor calls
  - `use2(obj, obj)`
    - Second move
  - `obj.field` if `obj` was moved
    - Access of fields in moved objects should be disallowed
  - `obj.field = obj;`
    - Should be like `obj.setField(obj);` where the first `obj` gets moved
  - Private fields may be accessed from "outside" in a method defined in the same class, breaking our assumptions
- How Rust handles similar examples: [playground example](https://play.rust-lang.org/?version=stable&mode=debug&edition=2018&gist=ec6688ff3bb3853e2af14d5afe21b28e)

### Version 1.1

- [x] Fix corner cases from version 1.0
    - [x] Improve analysis of classes without protocol ([ace740](https://github.com/jdmota/abcd-mungo/commit/ace740b69577bff1f237fbf101e12947ef3a7698))
    - [x] Apply all possible types to generics and return types of methods which code we do not own ([b33f7d](https://github.com/jdmota/abcd-mungo/commit/b33f7dea4b5f4180ff27e232a9fbf6a69219093d))
    - [x] Error if object with protocol is moved to a method/field which code we do not own ([2d54a9](https://github.com/jdmota/abcd-mungo/commit/2d54a91242d6476b052c9a8f337ecfcfb08c95fc))
    - [x] Do not allow method references of objects with protocol ([1acc02](https://github.com/jdmota/abcd-mungo/commit/1acc0205fb14e315cb3f24b9d10915476241da98))
    - [x] Detect moves to its own method ([ebd91d](https://github.com/jdmota/abcd-mungo/commit/ebd91dd15877382a53792e1f5762efef68b47415))
    - [x] Detect moves to constructor calls ([e0c9be](https://github.com/jdmota/abcd-mungo/commit/e0c9befb3acbf8f4f08d739dc6a0e2634ae848e7))
    - [x] Detect second moves like `use2(obj, obj)` ([891ab7](https://github.com/jdmota/abcd-mungo/commit/891ab7591b66f27459c021dfae3a2635425fb9b3))
    - [x] Do not allow field access on moved values ([5b2541](https://github.com/jdmota/abcd-mungo/commit/5b25410bf016c254a198470cbc66744bd2c5f615))
    - [x] Make sure the first `obj` in `obj.field = obj;` gets the `Moved` type ([7246e0](https://github.com/jdmota/abcd-mungo/commit/7246e02b943aa89dd9db6e783d09b44b3bee6b07))
    - [ ] Forbid private field access from "outside" in a method defined in the same class, which can breaking our assumptions
- [x] Add ability to specify the state of a parameter after a method call with `@MungoStateAfter` ([c86513](https://github.com/jdmota/abcd-mungo/commit/c865138bdfb013a083dce78f83b12b8edb24563e))
- [x] Ability to associate protocol definitions with already present classes or interfaces ([0446c2](https://github.com/jdmota/abcd-mungo/commit/0446c29ee693ebbbe78648f798f451b84d9896c2))
- [x] Add support for stub files ([38a3ed](https://github.com/jdmota/abcd-mungo/commit/38a3edc751575de7b320b0192f8f406cb2f93131))
- [x] Add support for droppable objects ([50f8e5](https://github.com/jdmota/abcd-mungo/commit/50f8e56e913654e66c3fc1ecfe7d8be91e60da11))
- [x] Rename `@MungoStateAfter` to `@MungoEnsures`. Add `@MungoRequires` for parameter types and use `@MungoState` for return types ([e7e810](https://github.com/jdmota/abcd-mungo/commit/e7e8101c5f45c89f11a5c5e18099b072c688a85d))

### Version 2.0

- [ ] Relax linearity (access permissions)

### Version 3.0

- [ ] Inheritance
- [ ] Generics support
- [ ] Collections support

## Proposals from thesis plan

- [x] Replacing the mungo.lib.Boolean enumeration with the standard boolean
    - Done in v1. Out of the box with Checker.
- [x] Improving of flow analysis around loops and switch statements
    - Done in v1. Out of the box with Checker and [3204d2](https://github.com/jdmota/abcd-mungo/commit/3204d201eea3bc34c17abfa68ec21ec44b16aa11).
- [x] Recognition of decisions made with if statements
    - Done in v1. Commit [3204d2](https://github.com/jdmota/abcd-mungo/commit/3204d201eea3bc34c17abfa68ec21ec44b16aa11).
- [x] Ability to associate protocol definitions with already present classes or interfaces
    - Done in v2. Commit [0446c2](https://github.com/jdmota/abcd-mungo/commit/0446c29ee693ebbbe78648f798f451b84d9896c2).
- [x] Adding support for droppable objects
    - Done in v2. Commit [50f8e5](https://github.com/jdmota/abcd-mungo/commit/50f8e56e913654e66c3fc1ecfe7d8be91e60da11).
- [ ] Generics support
- [ ] Collections support
- [ ] Adding support for state transitions depending on method arguments

### To consider

- We chose errors for correctness but, in certain situations in production, warnings might be preferable.

### Miscellaneous

- [ ] Improve errors messages
- [ ] Refactoring and clean up

### Other features

- [ ] Understand that exceptions and `System.exit(1);` will interrupt execution, and leave objects without completion
- [ ] Support state change depending on exceptions
- [ ] AND-States and OR-States?
- [ ] Inheritance? Protocols in interfaces?
    - Deal with multiple inheritance (since classes can implement more than one interface)
    - What if a class has a protocol, and implements an interface with a protocol as well?
    - Test if a protocol is a subtype of other protocol? How so?
    - What happens if we cast an object with protocol to `Object`? How to ensure its completeness? And casting back to its original class?
    - Disallow casting of ended, moved, null...
- [ ] Inference. To avoid too much need for annotations.
- [ ] Relax linear use of objects with protocol
    - [ ] Implement some type of ownership/borrowing system like Rust?
    - [ ] Check that if an object is moved to a different closure, that object is used to completion
        - Think of closures as objects with protocol (that forces its use) and that store references to other objects
    - [ ] Only owned objects can have its protocol completed unless the owner is in scope
        - For example, iterating over a collection and completing the protocol of its elements would be allowed if we could update the collection's type information indicating that it is holding to "ended" objects
- [ ] Memory leak detector
    - Make sure collections do not hold onto "ended" objects for too long
    - Warn if an object may be dropped (i.e. is in a state with `drop: end`) but it is being held onto

