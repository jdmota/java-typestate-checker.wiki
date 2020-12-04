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

## Idea

- `access(x.0, k)`: indicates that in that context, local variable `x` has access to the object referred by it, with fraction `k`.
- `access(x, k)`: indicates that in that context, we have access to local variable `x`, with fraction `k`. This controls if the local variable can be overwritten making it refer to a different object. 
- `access(y.x.0, k)`: indicates that in that context, the field `x` in object `y` has access to the object referred by it, with fraction `k`.
- `access(y.x, k)`: indicates that in that context, we have access to the field `x` itself in object `y`, with fraction `k`. This controls if the field can be overwritten making it refer to a different object.