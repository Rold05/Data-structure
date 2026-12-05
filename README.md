# SO1 - M1 Individual Compiler Artifact - Extension B: Integer Division

Independent prototype (it does **not** import or call the team compiler). It reads one arithmetic
expression, tokenizes it, builds an AST and emits a standalone Python file that prints the result.

* **Baseline language** (`baseline/`): unsigned decimal integers, `+`, `-`, `*`, parentheses;
  `*` binds tighter than `+`/`-`; equal-precedence operators associate left; results may be negative.
* **Extended language** (`extended/`): baseline plus `/` at the precedence of `*`, left-associative,
  quotient **truncated toward zero** (not Python `//`, which floors). Division by zero is a *runtime*
  error reported by the generated program (`Runtime error: division by zero`, exit code 1).

Tested with **Python 3.12.3** (standard library only; should work on 3.8+).

## Commands (run from this folder)

```
python compiler.py examples/example.expr -o out.py          # compile (extended language, default)
python out.py                                               # run the generated program -> 11
python compiler.py examples/example.expr -o out.py --tokens --ast   # show tokens and AST
python compiler.py FILE.expr -o out.py --version baseline   # use the baseline compiler
python tests/run_tests.py                                   # all automated tests (exit code 0 = all pass)
python tests/mutation_check.py                              # shows the suite detects floor division (//) instead of truncation
```

The generated file is self-contained (the `idiv` helper is embedded), so no extra module is needed.
On a compilation error the compiler prints stage, line, column and reason, exits with code 1 and
writes **no** output file. Windows: use `python` or `py`; macOS/Linux: `python3` if `python` is missing.

## Files

| File | Purpose |
|---|---|
| `automata.json` | DFA for integer literals (states, classes, transition table) as data |
| `common.py` | `CompileError`, DFA simulator (`dfa_longest_match`), AST nodes, AST printer |
| `baseline/{lexer,parser,codegen}.py` | Baseline implementation |
| `extended/{lexer,parser,codegen}.py` | Extended implementation (differences: `SLASH` token, `TERM_OPS`, `idiv` emission) |
| `compiler.py` | Command-line driver (`compile_source` is also used by the tests) |
| `tests/cases.json` | 12 core cases + 15 supplementary cases, with expected results and justification written before running |
| `tests/run_tests.py` | Runner: compares expected vs observed (including error stage/position and runtime errors), runs a fixed-seed family of 20 baseline-only expressions through both compilers, and checks a fresh copy of the project |
| `tests/mutation_check.py` | Replaces `idiv` by `a // b` in a temporary copy and lists the cases that fail (the check passes if the mutant is detected) |
| `tests/programs/`, `tests/generated/` | Test inputs and the Python emitted for each |
| `tests/results.md` | Results table written by the last run |
| `examples/` | `example.expr`, emitted `example_generated.py`, `example_trace.txt` (tokens + AST), expected output |

## Test design

* **12 core cases:** 6 valid (all three required examples, baseline-only regression, nested
  parentheses, associativity boundary), 2 lexical errors, 2 syntax errors, 2 extension cases
  (division by zero; truncation vs floor edge).
* **Supplementary cases** (not part of the 12): empty input, whitespace only, trailing tokens, missing
  operands, leading zeros, big integers, negative divisors, CRLF, baseline rejecting `/`.
* **Family:** 20 random baseline-only expressions (seed `20261204`). Expected values are computed by the
  generator while it builds each expression, not by Python's parser. Both compilers must match.
  This shows preserved behavior on those inputs; it is not a proof for all inputs.

## Assumptions and limits

* Leading zeros are accepted and read in base ten (`007` = 7). Characters outside the alphabet
  (including `.`, `$`, letters) are lexical errors; `\n`, `\r`, `\t` and space separate tokens.
* Integers are unbounded (Python `int`); the digit-count limit of `int()` is disabled in the compiler
  and in the generated code. Run time of arithmetic therefore grows with the number of digits.
* Measured limits (Python 3.12.3): parenthesis nesting of up to 330 levels compiles, 400 is rejected by the
  compiler as `Resource limit error` (Python's recursion limit). A chain of **200 or more** binary
  operations compiles, but the emitted file is rejected by Python itself (`SyntaxError: too many nested
  parentheses`), because every binary operation is emitted with its own parentheses to preserve grouping;
  chains of up to 190 operations run correctly. Use moderate input sizes.
* Division by zero is detected only at run time, because the compiler never evaluates expressions.

## Reused material and AI use

Reused/inspired by class material: transition-table simulation and recursive-descent structure.
Everything else was written for this artifact. **Update this section with your own authorship statement and
an accurate declaration of any AI assistance (purpose, what you incorporated, how you verified it).**
