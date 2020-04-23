<!-- ✔️ ❌ 🟨 -->

This table compares the checking capabilities between different versions of Mungo. Each line is justified by some tests, which include a `README.md` file with the results each tool outputs. On each test, the correct output is characterized by no errors being reported in `Ok.java` files and errors being reported in `NotOk.java` files.

| Features    | Original Mungo | Mungo Checker v1 | *Tests* |
| ----------- | -------------- | ---------------- | ------- |
| Basic checking | ✔️ | ✔️ | [basic-checking][t1]
| Decisions on enum values | ✔️ | ✔️ | [basic-checking][t1]
| Decisions on boolean values |  | ✔️ | [boolean-decision][t2]
| @MungoState |  | ✔️ | TODO
| Nullness checking |  | ✔️ | [nullness-checking][t3]
| Linearity checking |  | 🟨 [1] | TODO
| Force protocol completion | 🟨 | ✔️ | TODO
| Class analysis |  | ✔️ | TODO
| Protocol definitions for libraries |  |  | TODO
| Droppable objects |  |  | TODO
| Generics |  |  | TODO
| Collections |  |  | TODO
| Improved flow analysis |  | ✔️ | TODO

1. Some corner cases are not handled, namely, if an object with protocol is referenced in an object without protocol.

[t1]: https://github.com/jdmota/abcd-mungo/tree/jdmota/examples/comparison/basic-checking
[t2]: https://github.com/jdmota/abcd-mungo/tree/jdmota/examples/comparison/boolean-decision
[t3]: https://github.com/jdmota/abcd-mungo/tree/jdmota/examples/comparison/nullness-checking