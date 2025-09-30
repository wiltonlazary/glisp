# GLISP — Basis Description

> **Authority:** This document is the authoritative technical description. No abstractions or proposals beyond what is written here.

---

## Overview

GLISP (Grafted Lisp) is a homoiconic, multi-style surface language with a Lisp-like core.<br>
The language follows thermodynamic principles - simple, local rules that compose to create complex behaviors. Just as thermodynamics provides fundamental laws governing energy transformations without dictating specific configurations, the language provides core parsing rules that enable all surface syntaxes without prescribing one style. The parser applies mechanical transformations based on local context, never needing to understand the semantics of what it's parsing.
Recognizing that everything in computation is structured data undergoing transformation.

## Foundation

**Computational model**:<br>
Programming languages ​​are abstractions over a rigid computational model (machinery); in reality, everything will be reduced to the machine's operating mode.
Modern hardware, while optimized, is not fundamentally different in nature from the primordial computational machinery. Its function is to move/copy memory (units or blocks), maintain an execution pointer to apply calculations and transformations to that memory sequentially or parallelly, listen for events, and trigger actions—in short, operations on this same model. Creating too little abstraction will result in us having to deal with all the details of the machinery over time. Creating too much abstraction will distance us from reality and create accidental complexity along the way, and to solve the complexity we will create more complexity, to the point where the machinery itself becomes a mythical entity.

**The first abstraction (Structured data)**:<br>
Structured data is a way of abstracting memory units or blocks, here we call this abstraction Struct.<br>
Struct is a size bounded, indexed, (homogeneous or heterogeneous) structure, that has default name and type for each index position:<br>
[10, 20, "pillar"] typed as [_0::Int, _1::Int, _2::String].<br>
user named [w:10, h:1, t:"pillar"] typed as [w::Int, h::Int, t::String].<br>
mixed [w:10, 1, t:"pillar"] typed as [w::Int, _1::Int, t::String].<br>
Can be presented by precedence as:<br>
  Nil, struct with zero items (length zero, size zero).<br>
  Scalar, struct with only one primitive (machinery) item (length one, size of the primitive type).<br>
  Single, struct with one or more items (length is the item quantity, size is the sum of the items size).<br>
  Linked, link bounded structs (homogeneous or heterogeneous) (length is Nil, size is the same of the Single).<br>
  Indexed, length bounded structs (homogeneous only) (length is the actual item quantity, size is length * item_size).<br>

**The second abstraction (syntax transformers)**:<br>
Recognizing that different programming paradigms (command-line, functional, data-oriented, object-oriented, Lisp)
aren't fundamentally different - they're variations on structured data transformation via function application, wearing different syntactic clothes.
The mechanical syntax transformation from `date` or `date()` to `(date)`, `print x` or `print(x)` to `(print x)`, `add a b` or `add(a b)` to `(add a b)` ...
Reveals that we can bridge different syntactic styles through consistent, local transformations. This insight,
combined with careful whitespace handling (glues, associatives, grafts), enables the unification of various function application styles
and data structure recognition.<br>
**Glue transformers**:<br>
When an atom is prefixed or suffixed `glued` to a symbol configured in `#glue.prefix` and `#glue.suffix`.<br>
**Associative transformers**:<br>
When a symbol configured in `#associative.left` and `#associative.right`, appears `not glued` to any atom.<br>
**Graft transformers**:<br>
When an atom touches an open bracket (Head Graft - HG).<br>
When a close bracket touches an open bracket (Tail Graft - TG).<br>

**The third abstraction (function application forms)**:<br>
Function application has two fundamental forms that determine how space-separated sequences are interpreted.<br>
**Cmdfix**:<br>
Application-by-space or `#separator` with **zero or more** arguments; **highest precedence**; **left-associative**. Zero arguments creates application (`print` → `(print)`). In cmdfix contexts, use prefix `$` to get a reference without application.<br>
**Juxtfix**:<br>
Application-by-space or `#separator` with **one or more** arguments; **highest precedence**; **left-associative**. Zero arguments is a reference (`print` → `print`).<br>
**Context-dependent application**:<br>
Block sections and `()` delimiters create cmdfix contexts. Inline sections and data structures use juxtfix behavior. The `;` transformer converts juxtfix to cmdfix, while `$` prevents cmdfix application.<br>

### Mode Switchers & Atom Patterns

- **Semicolon `;`** — creates a sequence and forces cmdfix on each item (works everywhere):
  `a; b; c` ↦ `{(a) (b) (c)}` (evaluator returns the last result; parser preserves `{…}`).

- **Dollar `$` (prefix)** — prevents cmdfix on the head in cmdfix contexts:
  In cmdfix: `$f` ↦ `f`; `$f x y` ↦ `(f x y)`. In juxtfix: `$f` stays a reference; with args the collected form is `(f x y)`.

- **System atoms (pattern based)** — recognized mechanically by simple prefixes:
  `./` (current dir), `../` (parent), `://` (URL-like). No protocol validation; atoms collect until whitespace.

**Suspension Modes**:
```
GLISP recognizes that different contexts require different parsing rules.
Just as a violin string can vibrate in different modes to produce different harmonics,
the parser can suspend its normal rules in specific contexts:

"text"              # Suspends parsing for text
`raw`               # Suspends escaping for literals
§ mathematics       # Suspends evaluation for symbolic computation
key= value          # Suspends structure parsing for configuration

Each suspension mode serves a specific purpose, and the boundaries are always explicit.
This is not modal complexity - it's recognition that different domains have different natural notations.
```

### Emergent result from foundation

Functions receive input data and produce output data. Types are struct templates with defaults and logical constraints (concepts).
Effects are structured transformations of execution context.
Reactive streams are structured transformations of time-ordered data.
All emerge from the same mechanical principles.

---
*End of GLISP — Basis Description*