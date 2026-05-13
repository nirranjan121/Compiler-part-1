# Compiler Part 1 - Syntax Analysis

This project implements the first half of a compiler (Syntax Analysis) for a custom programming language (inspired by the Jack language from Nand2Tetris). It consists of a **Tokenizer** and a **Compilation Engine**.

## Components

1. **Tokenizer (`Tokenizer.java`)**: 
   - Reads the input source code file.
   - Ignores whitespace and comments.
   - Breaks the input into tokens: `keywords`, `symbols`, `identifiers`, `integer constants`, and `string constants`.
   - Outputs an intermediate tokenized format (e.g., `<keyword> class </keyword>`).

2. **Compilation Engine (`CompilationEngine.java`)**:
   - Takes the output from the Tokenizer.
   - Uses a recursive descent parser to match the sequence of tokens to the language grammar rules (such as `while` statements, `if` statements, `let` assignments, and expressions).
   - Emits an XML-like structure that encapsulates the parsed tree.

## Usage

1. **Provide Input Code:**
   Place your source code in `src/codefile.txt`.

2. **Tokenize:**
   Run the `Tokenizer` class. This will read from `src/codefile.txt` and generate `src/tokenedfile.txt`.
   
   ```bash
   javac src/Tokenizer.java
   java -cp src Tokenizer
   ```

3. **Parse (Compilation Engine):**
   Run the `CompilationEngine` class. This will parse the tokens from the source file and generate `src/Parseout.txt`.
   
   ```bash
   javac src/CompilationEngine.java
   java -cp src CompilationEngine
   ```

## Output Formats
- The Tokenizer outputs a sequence of classified tokens.
- The Compilation Engine outputs a nested structure grouping elements into `statements`, `expressions`, etc., following the grammar.
