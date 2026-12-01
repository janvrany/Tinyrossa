# Tinyrossa

*Tinyrossa* is an experimental compiler backend based on [Testarossa
 Intermediate Language][1], [ArchC][2] and [MachineArithmetic][3] implemented
 as part of Smalltalk-25, [our scientific
 programm](https://doi.org/10.1016/j.cola.2024.101275).

As for compilation per se, Tinyrossa is a traditional compiler. It takes a
program in the Testarossa Intermediate Language (TRIL), runs several
optimization passed (TRIL-to-TRIL transformations), generates native code for
desired target (TRIL-to-native transformation) and allocates registers (using
modified reverse linear scan algorithm).

As for the formal part, compilation step verification transforming both "before"
and "after" TRIL programs into [MachineArithmetic's][3] "computational core"
language and then proving both programs have required properties.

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

## How to load

### ...into Pharo, the easy way

The easiest way to try out Tinyrossa is to use provided
makefile that automatically downloads all the dependencies
(including Pharo) and builds an image with everything loaded:

    git clone --recurse-submodules https://github.com/janvrany/Tinyrossa.git
    cd Tinyrossa/pharo
    make
    make run

### ...into Smalltalk/X

#### The easy way

The easiest way to try out Tinyrossa is to use provided
makefile that automatically downloads all the dependencies
(including Smalltalk/X) and loads them into running environment:

    git clone --recurse-submodules https://github.com/janvrany/Tinyrossa.git
    cd Tinyrossa/stx
    make run

#### The hard(er) way

**NOTE**: The following instructions assume you have a recent
[Smalltalk/X jv-branch][3], i.e., a version newer than 2022-06-01.

 1. Clone the repository into some directory (say `/where/you/cloned/it/Tinyrossa`)

        git clone --recurse-submodules https://github.com/janvrany/Tinyrossa.git /where/you/cloned/it/Tinyrossa

 2. Install / clone dependencies:

    1. Load [MachineArithmetic][4]. Follow instructions in
       [README.md](https://github.com/shingarov/MachineArithmetic/blob/pure-z3/README.md#into-smalltalkx)

    2. Load [Pharo-ArchC][2]. Follow instructions in
       [README.md](https://github.com/shingarov/Pharo-ArchC/blob/pure-z3/README.md#into-smalltalkx)

 3. In Smalltalk/X, execute:

    ```
    "/ Tell Smalltalk/X where to look for Tinyrossa packages
    Smalltalk packagePath add: '/where/you/cloned/it/Tinyrossa'.

    "/ Load Tinyrossa
    Smalltalk loadPackage: 'BaselineOfTinyrossa'.
    ```

## License

MIT. See [LICENSE](LICENSE)


[1]: https://github.com/eclipse/omr/tree/master/doc/compiler/il
[2]: https://github.com/shingarov/Pharo-ArchC
[3]: https://jan.vrany.io/stx
[4]: https://github.com/shingarov/MachineArithmetic/
