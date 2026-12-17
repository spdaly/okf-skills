# okf-skills

A plugin that writes, checks and reads Open Knowledge Format (OKF) bundles for agents. These terms sit on top of the spec's own vocabulary (SPEC.md §2).

## Language

**The spec**:
The vendored OKF SPEC.md for the version the plugin targets. It is the only yardstick for conformance; upstream's own tools are not.
_Avoid_: upstream, the reference implementation

**Supports OKF vX**:
The claim that every Validator, Consumer and Producer in the plugin meets its role's test against the spec for version X. A current copy of the spec text is necessary but not enough.
_Avoid_: compatible with, targets

**Validator**:
A tool that judges a bundle. It meets its role when it calls a bundle conformant exactly when §11.1 does: no false errors and no missed violations.
_Avoid_: linter, checker

**Consumer**:
A tool that reads a bundle to answer questions or display it (the spec's term). It meets its role when it follows every §11.2 rule.
_Avoid_: reader, client

**Producer**:
A tool or agent instruction that writes or edits bundle files. It meets its role when it only ever writes conformant bundles.
_Avoid_: generator, writer

**okf-skills convention**:
A rule the plugin applies that OKF does not require. It may be stricter than the spec but never contradicts it, and it never fails a conformant bundle unless the user opts in.
_Avoid_: spec rule, best practice, lint (when meaning the spec)
