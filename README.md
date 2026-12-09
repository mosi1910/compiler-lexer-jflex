# Compiler lexer with JFlex

A lexical analyzer developed for a Compiler Design course. It reads a text file and prints formatted tokens for identifiers, keywords, operators, separators, and numeric literals.

## Run the sample

With JDK 11 or later, run these commands from the repository root. The generated lexer is included in the repository.

```bash
cd src
java Parser.java test.txt
```

The sample starts with these tokens. The GitHub Actions smoke test checks
these lines, including their line and column numbers.

```text
Keyword (class) - Line 1, Column 1
Identifier (MyClass) - Line 1, Column 7
Keyword (begin) - Line 1, Column 15
Keyword (int) - Line 2, Column 1
```

To regenerate the lexer, install JFlex and run `jflex Parser.flex` from `src/` before running the sample.

## Project files

- [Parser.flex](src/Parser.flex) defines the token patterns and output actions.
- [Parser.java](src/Parser.java) is the generated Java lexer.
- [test.txt](src/test.txt) is sample input for a manual check.
- [Project report](docs/report.pdf) documents the course work.

## Reuse

This project is provided for educational purposes. You may reuse or modify the code with proper attribution.
