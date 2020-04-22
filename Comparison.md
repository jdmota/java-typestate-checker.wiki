<!-- ✔️ ❌ 🟨 -->

| Features    | Original Mungo | Mungo Checker v1 | *Tests* |
| ----------- | -------------- | ---------------- | ------- |
| Basic checking | ✔️ | ✔️ | TODO |
| Decisions on enum values | ✔️ | ✔️ | TODO |
| Decisions on boolean values |  | ✔️ | TODO |
| @MungoState |  | ✔️ | TODO |
| Nullness checks |  | ✔️ | TODO |
| Linearity checks |  | 🟨 [1] | TODO |
| Force protocol completion | ✔️ [2] | ✔️ | TODO |
| Class analysis |  | ✔️ | TODO |
| Protocol definitions for libraries |  |  | TODO |
| Droppable objects |  |  | TODO |
| Generics |  |  | TODO |
| Collections |  |  | TODO |
| Improved flow analysis |  |  | TODO |

1. Some corner cases are not handled
2. Can be broken if objects are not used linearly