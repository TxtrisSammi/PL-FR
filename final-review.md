# Programming Languages Final Review

## Language Evaluation Criteria

- Readability: The ease with which programs van be read and understood
- Writability: The ease with chich a language can be used to create programs
- Reliability: Conformance to specifications (i.e. performs to its specifications)
- Cost: The ultimate total cost

## Von Neumann Architecture

- Computer Architecture Influence
  - Imperativer languages
    - Memory is seperate from CPU

```mermaid
graph TD
    %% Main nodes
    M["Memory (stores both instructions and data)"]
    IO["Input and output devices"]

    %% CPU Section with correct internal alignment (CU on right, ALU on left)
    subgraph CPU ["Central processing unit"]
        %% Group them Left-to-Right to make it wide
        direction LR
        CU["Control unit"]
        ALU["Arithmetic and logic unit"]
    end

    %% External connections (Defining the "Fetch-Execute" cycle path)
    M -- "Instructions and data" --> CPU
    CPU -- "Results of operations" --> M
    
    %% Internal CPU logic
    CU --> ALU

    %% I/O bidirectional connection
    CPU <--> IO
```

## Language Categories

- Imperative
- Functional
- Logic
- Markup

## Implementation Methods

- Compilation
  - Has Several Phases
    - Lexical analysis: Converts Characters in the source program into lexical units
    - Syntax analysis: Transforms lexical units into parse trees which represent the syntactic structure of the program
    - Semantic analysis: Generate intermediate code
    - code generation: Machine code is generated
- Pure Interpretation
- Hybrid Implementation Systems
- Compilation vs. Interpretation
  - Slow translation |  No translation
  - Fast execution |  slow execution
  - Errors are displayed after compiling |  Run-time errors can easily and immediatly be displayed
  - ???  | More space required
  - Execution of the program takes place only after the whole program is compiled | Execution fo the program happens after every lins is hekced
  - Any change in the source program after the compilation requires recompiling the entire code. |  Any change in the source program during the translation does not require retranslation of the entire code.

## Functional Programming: Lisp

- Syntax is based on lambda calculus
  - Lambda Calculus was introduced by mathematician Alonzo Church in the 1930s.

## ALGOL 60 Evaluation

- First language who's syntax was formally defined (BNF)

## The beginning of Timesharing: Basic

- Design Goals
  - Easy to learn and use for non-science students
  - Must be "pleasant and friendly"
  - Fast turnaround for homework
  - Free and private access
  - User Time is more important than computer time

## Pascal - 1971

- Designed for teaching structured programming

## C - 1972

- Designed for systems programming

## Scripting Languages for the Web

- Python
  - Dynamically typed

## The Flagship .NET: C\#

- Includes pointers, delegates. properties, enumeration types, a limited kind of dynamic typing, and ANONYMOUS TYPES.

## Syntax and Semantics

- Syntax: The form or structure of the expressions, statements, and program units
- Semantics: The meaning of the expressions, statements and program unit  - A grammar is ambiduous if and only if it generates a sentential form that has two or more distinct parse trees

## Syntax Analysis

- The syntax analysis portion of a language processor nearly always consists of two parts:
  - A low-level part called a lexical analyzer (mathematically, a finite automations based on a regular grammar)
  - A high-level part called a syntax analyzer, or parser (mathematically, a push-down automaton based on a context-free grammar, or BNF)

## Advantages of Using BNF to Describe Syntax

- Provides a clear and concise syntax description
- The parser can be based directly on the BNF
- Paresers based on BNF are easy to maintain

## REasons to Separate Lexical and Syntax Analysis

- Simplicity
- Efficiency
- Portability

## The Parsing Problem

- Two categories of parsers
  - Top Down - prpduce the parse tree, beginning at the root
  - Bottom Up - Produce the parse tree, beginning at the leaves

## Recursive-Descent Parsing

- Pairwaise Disjointness Test:
  - First terminal of each grammar must be unique for all grammars

## Bottom-up Parsing

- Each internal node is the root of a subree, whose leaves are a phrase.
- Shift Reduce Parsing Algorithm
  - Use example to practice

## Variables

- An abstraction of a memory cell
- Variables can be charactreized as a sextuple of attributes
  - Name
  - Address
  - Value
  - Type
  - Lifetime
  - Scope

## The Concept of Binding

- A binding is an association between an entity and an attribute, such as between a variable and its type or value, or between an operation and a symbol
- Binding time is the time at which a binding takes place.

## Static and Dynamic Binding

- A binding is static if it first occurs before run time and remains unchanged throughout program execution/
- A binding is dynamic if it first occurs during execution or can change during execution of the program
- Explicit/Implicit Declarations
  - An explicit declatration is a program statement used for declating the types of variables
  - An implicit declaration is a default mechanism for specifying types of variables through default conventions, rather than declaration statements
  - Basic, Perl, Ruby, JavaScript, and PHP provide implicit declarations       - Advantage: writability (a minor convenience)
    - Disadvantage: reliability (less trouble with Perl)

## Variable Attributes

- The lifetime of a variable is the time during which it is bound to a particular memory cell
- The scope of a variable is the range of statements over which it is visible.
- Static vs. Dynamic Scope
  - Static: search declaration, first locally, then in increasingly larger enclosing scopes, until one is found for the given name
  - Dynamic: Based on calling sequences of program units, not their textual layout (temporal vs. spatial)
