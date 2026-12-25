#machines-of-knowing

The previous machines solved problems of transmission, structure, and regulation. Each assumed that correction, once triggered, could in principle complete. Computation removes that assumption.

The problem here is not noise, form, or disturbance. It is finitude. More precisely, it is the possibility that a process of evaluation never finishes, or that no procedure exists that could finish it at all.

This is the limit case for knowing.

In the early twentieth century, mathematicians were trying to formalize what it means to decide whether a statement is true. The hope was that mathematics could be reduced to a mechanical procedure: feed a statement in, apply rules, and eventually obtain a verdict. The question was not whether humans could do this efficiently, but whether it was possible in principle.

Alan M. Turing and Alonzo Church independently showed that this hope was misplaced.

Turing framed the problem in terms of computation. He imagined an abstract machine that executes rules step by step on an unbounded tape. Such a machine is extremely simple. It has no understanding, no foresight, no interpretation. It follows rules mechanically. If anything could capture the idea of a procedure, this could.

The decisive result was not about speed or complexity. It was about termination.

There is no general procedure that can decide, for every possible program and input, whether that program will eventually halt or run forever. This is the halting problem. It is not a gap in ingenuity. It is a structural impossibility.

Some computations terminate. Some provably do not. And for some, there is no way to tell which is which without running them, possibly forever.

This is a new kind of failure.

In a channel machine, failure means the signal cannot be reliably reconstructed. In a generative machine, failure means well-formedness loses grip. In a regulatory machine, failure means the system leaves tolerance. In a computational machine, failure can mean that evaluation itself never completes.

Nothing breaks. Nothing explodes. The machine simply does not finish.

This matters because evaluation presupposes completion. To judge something correct or incorrect, admissible or inadmissible, true or false, the procedure that performs the judgment has to return an answer. If it does not, evaluability collapses, even if everything else remains intact.

Computation therefore introduces a hard boundary on correction.

Decidability is the property of a problem for which there exists a procedure that always terminates with a correct yes or no answer. Many problems are decidable. Many are not. Undecidability does not mean randomness or vagueness. It means that no matter how much ingenuity is applied, there is no terminating procedure that works in all cases.

Resource bounds sharpen the picture further. Even when a problem is decidable in principle, it may be infeasible in practice. Time, memory, and energy are finite. A computation that requires more resources than are available will fail to complete just as effectively as an undecidable one. From the standpoint of a running system, non-termination and infeasibility can be indistinguishable.

This is where computation connects back to evaluation under load.

A computational system operates by conserving assertions. Each step preserves the correctness of the computation relative to the rules. Nothing is guessed. Nothing is skipped. This conservation is the source of reliability. It is also the source of brittleness. When the computation does not halt, the system cannot shortcut its way to an answer without violating its own guarantees.

There is no graceful degradation here. Either the procedure finishes and yields a result, or it does not. Partial progress is not a judgment.

This distinguishes computational limits from the failures seen earlier. Noise can be absorbed by redundancy. Disturbance can be counteracted by feedback. Variation can be constrained by grammar. Undecidability cannot be repaired. It is not a matter of better engineering or stronger correction. It is a boundary imposed by the structure of computation itself.

These limits are not confined to abstract machines. Any system that evaluates by rule-following under resource constraints inherits them. Automated verification, formal proof systems, type checkers, planning algorithms, legal reasoning systems, bureaucratic procedures. Wherever evaluation proceeds by stepwise application of rules, termination becomes a live question.

This has a subtle consequence.

A system can be internally correct at every step and still fail to produce an answer. From the inside, nothing has gone wrong. From the outside, evaluability has vanished. The system cannot say yes or no. It cannot move on.

This is the failure mode unique to computation. Not error, not drift, not breakdown, but suspension.

Understanding this changes how certainty should be interpreted. Certainty is not just a matter of correct rules. It is a matter of procedures that finish. Where termination is not guaranteed, certainty is not even a coherent aspiration.

Computation therefore sets a hard ceiling on what correction can achieve. It shows that some distinctions cannot be decided, not because of noise or disagreement, but because evaluation itself has nowhere to go.

---

### **Mapping to the framework**

A computational machine operates under **constraint** imposed by rule-following, termination conditions, and finite resources.

Its **frame** consists of formal rules that govern state transitions.

Its **domain** is the set of inputs for which evaluation can be completed under those rules.

**Difference** appears as divergence in computational paths or states.

**Correction** preserves correctness step by step, conserving assertions without approximation.

**Failure** appears as non-termination, undecidability, or infeasibility, where evaluation cannot be completed.

Computation exposes the outer limit of correction. Beyond this point, there is no error to fix and no deviation to absorb. There is only the absence of an answer.

---

## **Core sources**

Alan M. Turing — “On Computable Numbers, with an Application to the Entscheidungsproblem” (paper)

Alonzo Church — “An Unsolvable Problem of Elementary Number Theory” (paper)

Michael Sipser — Introduction to the Theory of Computation

John E. Hopcroft, Rajeev Motwani, Jeffrey D. Ullman — Introduction to Automata Theory, Languages, and Computation

Hartley Rogers — Theory of Recursive Functions and Effective Computability


<!-- editorial-related-articles:start -->
## Related articles

**Consolidation group 07.05**

Related drafts proposed for consolidation.

**Machines of Knowing**

- [[Machines of Knowing/Machines We Keep Confusing|Machines We Keep Confusing]]
- [[Machines of Knowing/Feedback, Control, and Cybernetics|Feedback, Control, and Cybernetics]]
- [[Machines of Knowing/Knowing Under Constraint|Knowing Under Constraint]]
- [[Metastable Knowledge/Automata - The Minimum Machinery of Evaluability|Automata - The Minimum Machinery of Evaluability]]
- [[Machines of Knowing/Protocols and Distributed Agreement|Protocols and Distributed Agreement]]
- [[Metastable Knowledge/General Intelligence as Domain Coordination|General Intelligence as Domain Coordination]]

<!-- editorial-related-articles:end -->
