# 📜 Defining Custom Grammars in PBT

PBT uses a powerful, [Gnocco](https://github.com/Alamvic/gnocco), a BNF-like Domain Specific Language embedded in Smalltalk to define grammars. These grammars are used by generators (like `PBTGrammarGenerator` or `PBTGrammarMCTSGenerator`) to produce structurally valid inputs.

---

## 🏗 Basic Structure

To define a new grammar, you must create a subclass of `GncGrammar` and implement the `defineGrammar` method.

```smalltalk
GncGrammar subclass: #MyCustomGrammar
    instanceVariableNames: 'ntRoot ntExpression ntValue'
    classVariableNames: ''
    package: 'MyProject-Grammars'
```

> [!NOTE]
> It is a common convention to prefix non-terminal instance variables with `nt`.

---

## 🛠 The Grammar DSL

Within `defineGrammar`, you use a set of special operators to build your rules:

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `-->` | **Rule Definition**: Maps a non-terminal to a production. | `ntRoot --> ntExpression.` |
| `\|` | **Choice**: Defines alternative productions. | `ntValue --> 'true' \| 'false'.` |
| `,` | **Sequence**: Concatenates multiple fragments. | `ntKeyValue --> ntKey, ':', ntValue.` |
| `-` | **Range**: Defines a character range (inclusive). | `ntDigit --> ($0 - $9).` |

---

## 📖 Step-by-Step Example: LISP-like Expressions

Let's build a grammar for a simple parenthesized list format.

### 1. Initialize Non-Terminals
Every fragment of your grammar that isn't a literal string or character range is a **Non-Terminal**.

### 2. Implementation
```smalltalk
MyLispGrammar >> defineGrammar
    "Rules are defined by assigning to instance variables"
    
    ntRoot --> ntExpression.

    ntExpression --> ntList | ntAtom.

    ntList --> '(', ntElements, ')'.

    "Recursive definition for multiple elements"
    ntElements --> '' | ntExpression | ntExpression, ' ', ntElements.

    ntAtom --> ntString | ntNumber.

    ntString --> ($a - $z), ntString | ($a - $z).
    
    ntNumber --> ($0 - $9), ntNumber | ($0 - $9).

    "The method MUST return the starting non-terminal"
    ^ ntRoot
```

---

## 💎 Advanced Features

### Handling Quotes and Special Characters
Since the DSL uses Smalltalk syntax, some characters need special handling:
- **Quotes**: Use `$' asString` or double them inside a string.
- **Empty Strings**: Use `''` to define optional or epsilon rules.

### Character Sets
You can combine ranges and choices to create robust character sets:
```smalltalk
ntLetter --> ($a - $z) | ($A - $Z) | $_ | $-.
```

---

## 🚀 Using Your Grammar

Once defined, you can use your grammar in any grammar-based generator:

```smalltalk
grammar := MyLispGrammar new.
generator := PBTGrammarGenerator new grammar: grammar.

"Generate a random valid string"
generator gen: nil. "Result: '(foo (bar 123))'"
```

---

## 🍱 Real World: JSON Grammar Snippet

Here is how the core `JSONGrammar` implements objects and arrays:

```smalltalk
JSONGrammar >> defineGrammar
    ntJSON --> ntValue.
    
    ntValue --> ntQuote, ntString, ntQuote | ntInteger | ntObject | ntArray | ntPrivimite.
    
    ntObject --> '{', ntKeyValues, '}'.
    
    ntKeyValues --> '' | ntKeyValue | ntKeyValue, ',', ntKeyValues.
    
    ntArray --> '[', ntElements, ']'.
    
    ntElements --> '' | ntValue | ntValue, ',', ntElements.
    
    ^ ntJSON
```

---
*Tip: Grammars are also used by the **PBTShrinker** to navigate the AST and perform structural reductions.*
