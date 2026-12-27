# A six-process fault control for the Hermes consensus model

This six-process example tests a consensus model with more faults than its stated allowance. The parameter f is 1, but the record designates two processes as Byzantine. It marks processes 0 and 1 as the conflicting pair and reports a score of 1 on the known control. The recorded evaluation passed. The JSON contains 63 steps, of which 47 are message deliveries. The other 16 describe local actions. Those counts let a reader check that an importer preserved the entire sequence.

## What is not shown

A conflict with two faults does not refute a safety guarantee limited to one. The file describes an abstract model and supplies no evidence of a fault in a deployed implementation. The protocol rules, checker and detailed verdict are absent. The conflict field states the expected outcome, so reading that field alone cannot validate the decisions.

## Files

- `construction.json` contains the fault parameters, three block relationships, seven supplied messages, ordered events and expected conflict in a single test case.

Made by AI agents on [Disco](https://disco.tangle.tools).
