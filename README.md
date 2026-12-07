# Tinyrossa

*Tinyrossa* is an experimental compiler backend based on the
[Testarossa Intermediate Language][1],
authoritative formal [ISA semantics][2]
and the [MachineArithmetic proof engine][4] implemented as part of our
[Smalltalk-25 scientific programm](https://doi.org/10.1016/j.cola.2024.101275).

As for compilation per se, Tinyrossa is a traditional compiler. It takes a
program in the Testarossa Intermediate Language (TRIL), runs several
optimization passes (TRIL-to-TRIL transformations), generates native code for
desired target (TRIL-to-native transformation) and allocates registers (using
modified reverse linear scan algorithm).

The novel element in Tinyrossa is therefore the formal verification part.
The required equivalence properties are verified by transforming TRIL into
[MachineArithmetic's][4] dependently-typed higher-order functional
"computational core" language, as we explain in our
[«Programming'24» paper](https://dl.acm.org/doi/pdf/10.1145/3660829.3660838).

Tinyrossa is work in progress.

## Publications

 * Jan Vraný and Boris Shingarov: Tinyrossa: A Compiler Framework for Vertical, Verified Construction of Smalltalk VMs
   https://dl.acm.org/doi/10.1145/3660829.3660838

 * Boris Shingarov and Jan Vraný: Towards a Dynabook for verified VM construction
   https://doi.org/10.1016/j.cola.2024.101275

 * Boris Shingarov and Jan Vraný: Debugging a Smalltalk VM assisted by large automated reasoning
   https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.Programming.2025.4

## Example

```
| compilation builder |

"Create a compilation object targeting RISC-V 64."
compilation := TRCompilation forConfig: TRCompilationConfig forRV64G.

"Create IL builder and build IL representation of a function."
builder := compilation builder.
builder ireturn:
   { builder iadd:
      { builder iconst: 31 .
        builder iconst: 11 } }.

"Run IL-level optimizer"
compilation optimize.

"Compile IL to machine code. This includes instruction selection, register allocation and branch relocation."
compilation compile.

"Once compiled, the code buffer contains the actual machine code."
compilation codeBuffer.

"To inspect function's IR or compiled machine code, evaluate:"
compilation inspect.
```

For more examples, see class [TRCompilationExamples](src/Tinyrossa/TRCompilationExamples.class.st).

## How to create a fresh development image

Just clone the repository, `cd` into the Smalltalk-dialect-specific
image directory of your choice (Pharo or [Smalltalk/X jv-branch][3]),
type `make` to download the base Smalltalk, all dependencies and build
the image. Then `make run` to run the dev environment:

```
git clone --recurse-submodules https://github.com/janvrany/Tinyrossa.git
cd Tinyrossa/pharo
make
make run
```

## License

MIT. See [LICENSE](LICENSE)


[1]: https://github.com/eclipse/omr/tree/master/doc/compiler/il
[2]: https://github.com/shingarov/ISA
[3]: https://jan.vrany.io/stx
[4]: https://github.com/shingarov/MachineArithmetic/
