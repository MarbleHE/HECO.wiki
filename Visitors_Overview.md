# Visitors

There are different AST transformation stages that are implemented using the Visitor pattern.
It is important that the Visitors are applied in a specific order.
The following shows the intended order and briefly explains the responsibilities of each stage:

1. TypeCheckingVisitor
   - Checks that operands of expressions are compatible with each other with respect to datatype and secretness.
   - Generates a map of tainted nodes, i.e., statements and expressions that involve secret operands.
2. Compile-Time Expression Simplifier (CTES)
   - Performs various *traditional* compiler optimizations:
     - Peephole optimization
     - Common sub-expression elimination
     - Constant folding
     - Variable substitution
     - Dead code elimination
     - In-placing
4. SecretBranchingVisitor
   - Rewrites If statements on secret values with MUX statements.
6. LoopUnrollingVisitor
   - Unrolls loops that are compile-time known, either fully (if bounds are smaller than a threshold 𝛿) or partially (otherwise)
8. StatementVectorizer
   - Automatically batches ciphertext operations either on a statement or expression level.
   - Outputs constraints for the input of the ciphertext as well as the optimized program using batching.
9. RuntimeVisitor
   - Executes a given AST, for example, using SEAL-BFV for ciphertexts.
