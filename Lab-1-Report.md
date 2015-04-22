# Lab 1-1
## Design Specification
* Design a full adder with two half adder.
    * Inputs:
        * `ci`: Carry in.
        * `a`: Addend A.
        * `b`: Addend B.
    * Output:
        * `co`: Carry out.
        * `s`: Sum.
* Block diagram / Logic Diagram:

## Design Implementation
* The truth table is:

| `a` | `b` | `ci` | `s` | `co` |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0|1|0|1|0 |
| 0|1|1|0|1 |
| 1|0|0|1|0 |
| 1|0|1|0|1 |
| 1|1|0|0|1 |
| 1|1|1|1|1 |

So we connect two half adder together:
* Assign `a+b`’s sum to `t0`, carry out to `t1`;
* Assign `t0+ci`’s sum to `s`, carry out to `t2`;
* Assign `co` as `t1|t2`.

The half adder is like this:
* `sum=a^b;` `cout=a&b;`

## Discussion
* We can still combine all the logic gates together instead of writing the half adder module, but writing an independent module is better for a bigger scale designing in the future.

## Conclusion
* The modules can be used for more than one time.
* A module’s output can’t directly connect to another module’s input. We can use wire to be the bridge.
* Result

## References
* Prof. Hsi-Pin Ma’s handouts.