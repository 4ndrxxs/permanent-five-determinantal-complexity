# Determinantal complexity of the five-by-five permanent

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#permanent-and-hessian-results).

How small can an affine-linear determinantal representation of the generic five-by-five permanent be?

## Partial result

Every such representation over a characteristic-zero field has size at least 21. Over the complex numbers the recorded upper bound is 31. The included refinements constrain the common kernel at size 21. The exact minimum remains open.

## Proof

The main Lean files are listed in reading order.

- [PermanentFiveStatement](verification/permanent/PermanentFiveStatement.lean)
- [PermanentEndpointInterval](verification/permanent/PermanentEndpointInterval.lean)
- [PermanentFullLine](verification/permanent/PermanentFullLine.lean)
- [PermanentTenKernel](verification/permanent/PermanentTenKernel.lean)
- [PermanentFifteenExclusion](verification/permanent/PermanentFifteenExclusion.lean)
- [PermanentShapeClassification](verification/permanent/PermanentShapeClassification.lean)
- [PermanentTransferFaithful](verification/permanent/PermanentTransferFaithful.lean)
- [PencilFourPrime](verification/permanent/PencilFourPrime.lean)
- [PermanentIntervalStatement](verification/permanent/PermanentIntervalStatement.lean)
- [PermanentLineStatement](verification/permanent/PermanentLineStatement.lean)
- [PermanentEndpointStatement](verification/permanent/PermanentEndpointStatement.lean)
- [PermanentStripStatement](verification/permanent/PermanentStripStatement.lean)

The exact minimum remains open. The lower and upper bounds in this repository are specific to the five-by-five permanent.

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://www-verimag.imag.fr/~grenetb/publis/Gre11.pdf)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
