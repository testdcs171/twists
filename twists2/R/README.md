# Project 1 (MiniTS Interpreter)
My implementation of Project 1 MiniTS Interpreter is under the KLang `pure-hm` dialect. My MiniTS interpreter can process source codes through parsing, type checking, and evaluation.


## My submitted files
- **`syntax.kl`**
  - This is where the AST types and constructors will be declared.
- **`parser.kl`**
  - This works by converting the MiniTS source code into an AST.
- **`checker.kl`**
  - This validates types before the program executes.
- **`eval.kl`**
  - This handles evaluation and execution, and also manages the environment and store.
- **`minits.kl`**
  - This integrates the parser, checker, and evaluator.
- **`tests.kl`**
  - This verifies if the interpreter behaves as its expected to do so.
- **`dialect.txt`**
  - This specifies the KLang dialect I used which is pure-hm.


## How to execute my tests
In order to execute my test cases, we just run the command:

```sh
klangb run --dialect pure-hm tests.kl
```
In like manner, the test file can just be compiled and run directly in the KLang Web IDE. My test file has at least 127 test cases which already includes the sample cases that were provided in the specifications and also extra edge cases. The test cases test parsing, type checking, evaluation, variable declarations, assignments, functions, closures, records, control flow, scoping, and error handling. The output will indicate if each test case successfully passed or failed.

## Public Interface

### Parser
```
parse : String -> Result Program ParseError
```

### Type Checker
```
checkExpr : Expr -> TypeEnv -> Result Type TypeError
checkStmt : Stmt -> TypeEnv -> Result TypeEnv TypeError
checkProgram : Program -> Result Unit TypeError
```

### Evaluator
```
evalExpr : Expr -> Env -> Store -> Result (Pair Value Store) RuntimeError
execStmt : Stmt -> Env -> Store -> Result (Pair Env Store) RuntimeError
execProgram : Program -> Result Execution RuntimeError
```

### MiniTS
```
run : String -> Result Execution Error
getGlobal : Execution -> String -> Option Value
```

In my implementation, I used a generic `Pair` type to represent the 2 values that are returned during expression and statement evaluation.

## My implementation 
### Syntax (syntax.kl)
- It defines the abstract syntax tree (AST) of the MiniTS language.
- It declares the types and constructors for the expressions, statements, operators, and the programs.
- It gives the common structures that are used by the parser, type checker, and evaluator.

### Parser (parser.kl)
- It parses the source code directly without having to use a separate lexer.
- It handles whitespace, comments, operator precedence, and associativity already.
- It uses parser combinators and backtracking.
- It rejects invalid syntax and invalid literals.
- It determines the position of parse errors by using the remaining input.

### Type Checker (checker.kl)
- It uses type environments to keep track of the variable names and their types.
- It handles variable declarations, lexical scoping, functions, and records.
- It also checks the types of expressions and statements before executing them.
- It checks the entire program which includes even the branches that may not be executed.

### Evaluator (eval.kl)
- It uses an environment to map the variable names to locations.
- It uses a store to map the locations to their corresponding values.
- It allocates fresh locations for variable declarations and function parameters.
- It supports lexical scoping and mutable closures.
- It handles left to right evaluation as well as short-circuit evaluation.
- It returns runtime errors when it encounters invalid operations.

### MiniTS Interpreter (minits.kl)
The `run` function integrates the 3 stages of the interpreter:
1. Parses the source code.
2. Type checks the entire program.
3. Executes the program if parsing is successful and type checking is also successful.

The `getGlobal` function works by retrieving the current value of a global variable after execution.
## Recipe R: repeat
`repeat (n) { ... }` desugars to a scoped numeric counter and while loop. The count is evaluated once. Nonpositive counts run zero times; positive fractional counts round up by the loop condition. The internal name `$repeat` cannot be written as a MiniTS identifier. Nested repeats have separate scopes.

Run `klangb run --dialect pure-hm tests.kl`. Compilation not verified.
