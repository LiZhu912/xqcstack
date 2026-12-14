---
name: principle-sequence-verifiable-units
description: "Break multi-step work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself."
disable-model-invocation: true
---

# SEQUENCE WORK INTO VERIFIABLE UNITS

one change. check. next change. check. not fifty changes and a prayer.

Order work as small units that each end in a state you can check, and don't advance until the current one is green. in a sweep or migration each unit is: known-good state, one change, run the check, proceed. run the check even when a tool did the edit.

Deliver in the order that proves the work: failing test, then fix. subtraction, then reshape. baseline, then treatment. each commit lands on its own.
