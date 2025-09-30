# GLISP — Parser Description

> **Authority:** This document is the authoritative technical description. No abstractions or proposals beyond what is written here.

---

# Part I: Foundation

## Overview

The parser operates as a stream processor that transforms source text into abstract syntax trees through mechanical pattern recognition. These patterns, configured through directives, enable the same core language to express command-line, functional pipelines, object-oriented systems, effect handlers, reactive streams, and traditional Lisp - all within the same program.

Key properties include streaming parse capability (the parser never needs to see the whole program), deterministic transformations (the same input always produces the same AST), preserved source locations (every element tracks where it came from), configurable syntax (directives customize parsing behavior), and complete structural expressiveness (all computational patterns emerge from the same rules).

## Core Concepts

The parser works with fundamental data types. **AtomDatum** represents contiguous non-whitespace characters like identifiers, numbers, transformers, or abstract markers. **ListDatum** represents delimited sequences that preserve their delimiter type - parentheses for application, brackets for structs, braces for blocks, angle brackets for symbolic expressions, double brackets for arrays, floor/ceiling brackets for binary patterns.

The parser is always inside some collection context, starting with the TOP section (the source body). It maintains a buffer of atoms being collected and closes this buffer when it hits boundary markers. The mechanical process of collecting, detecting patterns, and closing buffers creates all of GLISP's syntactic richness - from simple commands through complex effect handlers and reactive systems.

## Function Application Forms

GLISP distinguishes between two fundamental application forms:

**Cmdfix (Command Application):**
- Zero or more arguments create application
- `print` → `(print)` (zero-arg application)
- `print x` → `(print x)` (with arguments)
- Primary contexts: Block sections, `()` delimiters
- Use `$` prefix to prevent application: `$filter` → `filter`

**Juxtfix (Juxtaposition Application):**
- One or more arguments create application
- `print` → `print` (reference, no application)
- `print x` → `(print x)` (with arguments)
- Primary contexts: Inline sections, data structures
- Use `;` to force cmdfix: `print; save` → `{(print) (save)}`

## Transformer Spacing Rules

**Spaced:** Requires whitespace on BOTH sides
- Section trigger: `x : y` (spaced colon)
- Infix: `a + b` (spaced plus)
- Associative: `x | y` (spaced pipe)
- Effect: `x ! y` (spaced exclamation)

**Glued:** NO whitespace on specified side(s)
- Prefix glue: `'x`, `--x`, `&data`, `$filter` (glued left)
- Suffix glue: `x:y`, `x.field`, `x~>y` (glued right)
- LHS-glued: `x: y`, `x:\n  y` (no left space, any right)

---

# Part II: Parser Mechanics

## The Fundamental Algorithm

The GLISP parser operates through two mutually recursive functions that form the heart of the system. When `parse_list` encounters non-delimiter characters, it calls `parse_atom`. When `parse_atom` completes and finds certain patterns (like an opening delimiter immediately following), it calls `parse_list`. This mutual recursion naturally handles arbitrary nesting without exceptions or complex state machines.

```
# The conceptual structure (pseudocode, not GLISP implementation)
function parse_atom(context):
  # Collect characters into buffer
  # Check for glue patterns (attached transformers)
  # Check for head-graft (delimiter touching)
  # Return atom or recurse into parse_list

function parse_list(context):
  # Process items until closing condition
  # For each non-delimiter, call parse_atom
  # For each delimiter, recurse with parse_list
  # Return completed list when termination reached
```

## Whitespace Intelligence

When the parser consumes whitespace, it doesn't just skip over it - it gathers critical intelligence that shapes parsing decisions. The whitespace consumer tracks how many newlines were encountered (which determines line boundaries), the current indentation level (which determines block structure), and any effect markers (which determine execution context). This information guides whether newlines act as statement boundaries or mere spacing, whether indentation indicates a nested block, whether zero whitespace enables special patterns like grafting, and whether effect contexts are active.

```
# Conceptual pseudocode
function consume_whitespace():
  newline_count = 0
  indent = 0
  effect_markers = 〚〛
  
  while is_whitespace(current_char()):
    if current_char() == '\n':
      newline_count = newline_count + 1
      indent = 0
    elif current_char() == ' ':
      indent = indent + 1
    elif current_char() == '\t':
      if indent == 0: error("No tabs in leading indentation")
    elif current_char() == '#' and peek() == ' ':
      # Comment detected - skip to end of line
      skip_to_newline()
      newline_count = newline_count + 1
      indent = 0
    advance()
  
  return [newlines: newline_count, indent: indent, effects: effect_markers]
```

## Collection Contexts (Sections)

The parser is always inside some collection context, which we call a section. The TOP level of your source file is a section. When you write an if statement, its body is a section. When you open parentheses, you're in a delimited section. Each section knows how it will terminate - the TOP section ends at EOF, delimited sections end at their closing delimiter, indented sections end when the indentation decreases.

Sections behave differently based on how they're created:
- **Block sections** (trigger + newline): Each line is cmdfix mode
- **Inline sections** (trigger + content): Content is juxtfix mode
- **Delimited sections**: Mode depends on delimiter type

```
# Conceptual pseudocode
function create_section(parent, termination_condition, indent_level, mode):
  return [
    items: 〚〛                    # Collected items
    parent: parent               # Enclosing section
    termination: termination_condition
    indent: indent_level
    mode: mode                   # 'cmdfix' or 'juxtfix'
    
    add_item: function(item) [ 
      if mode == 'cmdfix' and is_atom(item):
        items.append(wrap_application(item))
      else:
        items.append(item)
    ]
    
    materialize: function() [    # Called when section completes
      if items.length == 0:
        error("Empty section")
      elif items.length == 1 and is_list(items〚0〛):
        return items〚0〛          # Single list collapses
      elif items.length == 1:
        return wrap_with_delimiters(items〚0〛)
      else:
        return wrap_with_delimiters(items)
    ]
  ]
```

## Boundary Detection and Item Creation

Boundaries determine when the parser closes its current collection buffer and what happens next. When parsing undelimited sequences like `print hello world`, the parser collects these atoms into a buffer. When it hits a boundary (like a newline in an undelimited context), it must decide what to do with the collected atoms.

The decision depends on the current section's mode:
- **Cmdfix mode**: Single atoms become applications `print` → `(print)`
- **Juxtfix mode**: Single atoms remain as references `print` → `print`
- **Both modes**: Multiple atoms become applications `print hello` → `(print hello)`

```
# Conceptual pseudocode
function handle_boundary(boundary_char):
  buffer_contents = close_current_buffer()
  
  # Apply mode-specific rules
  if current_section.mode == 'cmdfix':
    if buffer_contents.is_single_atom():
      item = wrap_with(application_delimiters, buffer_contents)
    else:
      item = wrap_with(application_delimiters, buffer_contents)
  else:  # juxtfix mode
    if buffer_contents.is_single_atom():
      item = buffer_contents  # Reference
    elif buffer_contents.is_multiple_atoms():
      item = wrap_with(application_delimiters, buffer_contents)
  
  if boundary_char == ';':  # Semicolon: creates sequence, forces cmdfix
    current_items = flush_current_items()
    sequence = create_cmdfix_sequence(current_items)
    current_section.add_item(sequence)
    
  elif boundary_char == '\n':  # Newline: context-dependent
    if in_delimited_context():
      continue_collecting()  # Just whitespace in lists
    else:
      current_section.add_item(item)
      start_new_buffer()
      
  elif boundary_char == ':' and was_spaced():  # Section trigger
    current_section.add_item(item)
    if next_char_is_newline():
      child = create_section(current_section, 'dedent', next_indent(), 'cmdfix')
    else:
      child = create_section(current_section, 'inline', current_indent(), 'juxtfix')
    parse_into(child)
    current_section.add_item(child.materialize())

  elif boundary_char == '!' and was_spaced():  # Effect trigger
    current_section.add_item(item)
    if next_char_is_newline():
      child = create_effect_section(current_section, 'dedent', next_indent(), 'cmdfix')
    else:
      child = create_effect_section(current_section, 'inline', current_indent(), 'juxtfix')
    parse_into(child)
    current_section.add_item(child.materialize())

  elif boundary_char == '§' and was_spaced():  # Symbolic trigger
    current_section.add_item(item)
    child = create_symbolic_context(current_section)
    parse_into(child)
    current_section.add_item(child.materialize())
```

## Mode Switching Transformers

GLISP provides two special transformers that switch between application modes:

**Semicolon (`;`) - Forces Cmdfix:**
The semicolon creates a sequence and forces cmdfix application on each item. This works in any context:
```glisp
# Inline section (normally juxtfix)
x : print; save          # → {(print) (save)}

# In struct
[x: (a; b; c)]          # → [(: x {(a) (b) (c)})]

# In array
〚a; b; c〛               # → 〚{(a) (b) (c)}〛
```

**Dollar (`$`) - Prevents Cmdfix:**
In cmdfix contexts, the dollar prefix prevents application:
```glisp
# Block section (normally cmdfix)
x :
  print                  # → (print)
  $filter                # → filter (reference)
  $filter data          # → (filter data)
```

## Suspension Modes

GLISP recognizes different contexts require different parsing rules through suspension modes:

```glisp
"text"              # Text suspension - needs quotes, interpolates
`raw`               # Raw suspension - needs backticks, literal
§ mathematics       # Math suspension - until boundary
key= value          # Line suspension - until newline

# Each suspension mode has specific parsing rules
# Parser switches context based on trigger
```

## Glue Transformers (Attached Transformers)

Glue transformers are characters that attach directly to atoms without intervening whitespace. When the parser completes an atom and finds a configured glue character immediately following, it creates a synthetic list structure. This mechanical transformation turns `x:42` into `(: x 42)`, `data~>stream` into `(~> data stream)`, and `&data` into `(& data)` - the parser creates a list with the glue character as the transformer.

The `$` prefix is also a glue transformer, but with special semantics for preventing cmdfix application:
```glisp
$filter             # → filter (not ($ filter))
$add                # → add (not ($ add))
```

```
# Conceptual pseudocode
function complete_atom_parsing(atom_buffer):
  next_char = current_char()
  
  # Check for dollar prefix (special handling)
  if atom_buffer.starts_with('$'):
    # Return the atom without the $, marking it as reference
    return create_atom(atom_buffer.substring(1), reference=true)
  
  # Check for suffix glue (like : or :: or ~> or =)
  if next_char in configured_suffix_glue:
    advance()  # Consume the glue character
    
    # Special handling for line capture (=)
    if next_char == '=' and is_line_capture_context():
      # Capture everything until newline
      line_content = capture_until_newline()
      synthetic_list = create_list(
        delimiter: application_delimiters,
        elements: 〚
          ':',                    # Create binding pair
          create_atom(atom_buffer),
          create_string(line_content)  # As interpolating string
        〛
      )
      return synthetic_list
    
    # Regular suffix glue
    synthetic_list = create_list(
      delimiter: application_delimiters,
      elements: 〚
        next_char,              # The glue character becomes the transformer
        create_atom(atom_buffer),  # The left operand
        parse_next_element()    # Parse the right operand
      〛
    )
    return synthetic_list
  
  # Check for prefix glue (like &, share&, etc.)
  if atom_buffer in configured_prefix_glue:
    # Create synthetic list with atom as transformer
    synthetic_list = create_list(
      delimiter: application_delimiters,
      elements: 〚
        create_atom(atom_buffer),  # The prefix becomes the transformer
        parse_next_element()       # Parse the operand
      〛
    )
    return synthetic_list
  
  # No glue - just return the atom
  return create_atom(atom_buffer)
```

## Graft Transformers (Zero-Whitespace Connections)

Grafts occur when structures touch with zero intervening whitespace. Head-graft happens when an atom directly touches an opening delimiter, transforming `print(x)` into `(print x)` and `async{body}` into `(async {body})`. The atom becomes the head of the list that follows. Tail-graft happens when a closing delimiter directly touches another opening delimiter, transforming `f(x){y}` into `(f x {y})` and `handler[handlers]{body}` into `(handler [handlers] {body})`. The second list gets appended to the first.

```
# Conceptual pseudocode
function check_for_head_graft(atom):
  # After parsing atom, check what immediately follows
  if current_char() in opening_delimiters:
    # Head-graft detected!
    list = parse_list()
    list.prepend(atom)  # Atom becomes head
    return list
  
  return atom  # No graft

function check_for_tail_graft(list):
  # After closing delimiter, check what follows
  advance_past_closer()
  
  if current_char() in opening_delimiters:
    # Tail-graft detected!
    tail = parse_list()
    list.append(tail)
    return list
  
  return list  # No graft
```

## Parsing Precedence

When parsing an atom with potential transformations, the parser follows this precedence:

1. **Suffix glue** - Checks first when no space after atom
2. **Head-graft** - Checks if opening delimiter immediately follows
3. **Regular parsing** - If neither applies

This precedence explains patterns like:
```glisp
val f:[x] => x + 1   # : takes precedence over potential head-graft
val f [x]: x + 1     # Space prevents glue (reserved for future features)
```

## Spaced Transformers (Infix and Associative)

Unlike glue transformers that attach directly, spaced transformers are recognized after collecting multiple atoms in a buffer. When the parser reaches a boundary and examines its buffer, it checks for configured transformers and rearranges the contents accordingly.

For infix transformers using juxtfix application (like arithmetic), the parser folds left without precedence. Finding `a + b * c` in the buffer, it creates `(+ a b)` first, then `(* (+ a b) c)`. 

For associative transformers using cmdfix application (like pipes), the parser considers associativity direction and may create sections for multi-line constructs.

```
# Conceptual pseudocode
function process_buffer_with_transformers(atoms):
  # Scan for transformers
  transformers = atoms.filter(a => is_configured_transformer(a))
  
  if transformers.is_empty():
    # No transformers - apply mode rules
    if current_section.mode == 'cmdfix':
      if atoms.length == 1:
        return wrap_as_application(atoms〚0〛)
      else:
        return wrap_as_application(atoms)
    else:  # juxtfix
      if atoms.length == 1:
        return atoms〚0〛  # Reference
      else:
        return wrap_as_application(atoms)
  
  # Process infix transformers left to right
  result = atoms〚0〛
  i = 1
  
  while i < atoms.length:
    if atoms〚i〛 in infix_transformers and i + 1 < atoms.length:
      # Create (transformer left right)
      result = create_list(
        delimiter: application_delimiters,
        elements: 〚atoms〚i〛, result, atoms〚i + 1〛〛
      )
      i = i + 2
    elif atoms〚i〛 in associative_transformers:
      # Handle associative patterns (pipes, etc.)
      result = handle_associative_pattern(result, atoms〚i〛, atoms〚i+1:〛)
      break
    else:
      i = i + 1
  
  return result
```
## Advanced Mechanics: Sibling Grouping

The parser uses limited lookahead for sibling grouping - an advanced mechanical rule for control structures. When the parser encounters a configured sibling keyword (like `if`, `try`, `with_handler`) followed by a section trigger, it uses near-by short-range forces to watch for related keywords (`elseif`, `else`, `catch`, `finally`) at the same indentation level.

# Conceptual pseudocode

```
function handle_sibling_group(first_keyword):
  group = find_sibling_configuration(first_keyword)
  if group == null: return null
  
  base_indent = current_indent()
  collected = 〚(first_keyword, parse_section())〛
  
  # Use near-by short-range forces to detect siblings
  while peek_keyword_at_indent(base_indent) in group:
    sibling = advance_to_keyword()
    collected.append((sibling, parse_section()))
  
  return create_grouped_structure(collected)
```

This uses local context - checking for keywords at the same indentation level immediately following. The mechanics remain deterministic and configuration-driven, using near-by pattern detection.

## Pattern Recognition

After parsing certain structures, the parser checks for patterns that have semantic significance. For example, after parsing a list with struct delimiters (brackets by default), it checks if items follow struct patterns. All `[]` lists are recognized as structs, which can contain positional entries, named entries, or both.

```
# Conceptual pseudocode
function check_struct_pattern(list):
  if list.delimiter != struct_delimiter: return false
  
  # All [] lists are structs
  # Can contain any mix of:
  # - Positional items (assigned default names _0, _1, _2...)
  # - Pairs (: name value)
  # - Parameters (-- name)
  # - Rest collectors (* name)
  # - Abstract markers (?)
  return true
```

The parser only mechanically identifies these patterns. It marks structures for the evaluator's semantic interpretation but assigns no meaning itself.

## Section Type Tagging

When materializing a section, the parser mechanically checks if the last item is `::Type` where `::` has no left operand (standalone tag transformer). This follows simple positional rules:

```
# Conceptual pseudocode
function materialize_section(items):
  # Check if last item is standalone type tag
  if items.length > 0 and is_standalone_tag(items.last()):
    if items.length == 1:
      # Single item - section collapses to it
      return items〚0〛
    else:
      # Last item tags the section
      type_tag = items.last()
      section_items = items〚0...-1〛  # All except last
      return create_list(
        delimiter: application_delimiters,
        elements: 〚"::", wrap_items(section_items), type_tag〚1〛〛
      )
  else:
    # Normal materialization
    return apply_standard_section_rules(items)
```

This enables type annotations for all constructs:
```glisp
# Tags entire section
[x] =>
  val doubled: x * 2
  doubled
  ::Int
# ↦ (=> [x] (:: {(: (val doubled) (* x 2)) doubled} Int))
```

---

# Part III: Configuration System

## Default Configuration

GLISP's behavior is controlled through configuration directives. Each directive controls a specific aspect of parsing, from which characters act as delimiters to which keywords trigger special grouping behavior. The configuration is designed to support all programming paradigms while maintaining internal consistency.

```glisp
#directive="#"                        # Directive prefix
#comment="#"                          # Comment prefix (requires space)
#string=["escaped":"\"\"" "raw":"``" interpolator:"«»"] # String delimiters (struct notation)
#separator=〚","〛                      # Comma acts like whitespace (array)
#sequence=〚";"〛                       # Semicolon creates sequences, forces cmdfix (array)
#glue=[
  "prefix": [
    "quote": "'",       # 'x quotes expressions
    "quasiquote": "''", # ''x creates templates
    "unquote": "~",     # ~x unquotes in templates
    "splice": "~*",     # ~*x splices in templates
    "meta": "@",        # @x adds metadata
    "spread": "...",    # ...x spreads collections
    "param": "--",      # --x creates parameters
    "lens": "lens",     # lens x creates lens
    "juxt": "$",        # $x prevents cmdfix application
    # Memory marks
    "own": "&",         # &x transfers ownership
    "share": "share&",  # share&x reference counts
    "borrow": "borrow&", # borrow&x temporary access
    "copy": "copy&",    # copy&x explicit copy
    "acquire": "acquire&", # acquire&x manual alloc
    "release": "release&", # release&x manual free
    "pin": "pin&",      # pin&x locks in memory
    "unpin": "unpin&",  # unpin&x unlocks memory
  ],
  "suffix": [
    "nav": ".",         # x.y navigates entries
    "cascade": "..",    # x..y cascades operations
    "pair": ":",        # x:y creates pairs
    "tag": "::",        # x::T tags types
    "stream": "~>",     # x~>y creates stream
    "channel": "<~>",   # x<~>y creates channel
    "bind": "<-",       # x<-y monadic bind
    "send": "->",       # x->y message send
    "line": "=",        # x= captures line until newline
  ]
]
#section=["trigger":":" "materialize":"{}"]    # Section configuration
#structure=["materialize":"[]"]                # Structure configuration (no trigger)
#effect=["trigger":"!" "materialize":"{}"]     # Effect configuration
#symbolic=["trigger":"§" "materialize":"⟨⟩"]   # Symbolic configuration
#bracket=〚"()" "[]" "{}" "⟨⟩" "〚〛" "⌊⌋"〛       # Recognized brackets (array)
#apply=〚"()"〛       # Application delimiters (array)
#array=〚"〚〛"〛       # Array delimiters (array)
#block=〚"{}"〛       # Block delimiters (array)
#struct=〚"[]"〛      # Struct delimiters (array)
#binary=〚"⌊⌋"〛      # Binary pattern delimiters (array)
#infix=〚            # Left-associative, no precedence (array)
  "+" "-" "*" "/"   # Arithmetic
  "==" "!=" "<=" ">=" "<" ">"  # Comparison
  "&&" "||"         # Logical
  "in" "is" "as"    # Type operations
  "or" "and"        # Type/logical combinations
  "has" "where"     # Constraint operations
〛
#associative=[      # Directional folding (struct)
  "left": 〚
    "="             # Mutation
    "<-"            # Monadic extraction
    "=>"            # Lambda
    "|>" "|" ">>"   # Pipes
    "!>" "&>" "!!>" # Async/lazy/parallel
    "~>" "<~>"      # Channels/streams
    "with" "handle" # Operations
  〛,
  "right": 〚
    "<|" "|<" "<<"  # Reverse pipes
    "<~"            # Channel receive
    "throws" "raises" # Error propagation
  〛
]
#sibling=〚          # Control structure grouping (array)
  〚"try" "catch" "finally"〛,
  〚"if" "elseif" "else"〛,
  〚"with_handler" "with_effect" "with_context"〛,
  〚"match" "case" "default"〛,
  〚"for" "while" "until"〛,
  〚"async" "await" "yield"〛
〛
#declaration=〚"val" "var" "rec" "export" "async" "arena"〛
```

**Evaluator conventions (NOT parser configuration):**
* Atoms starting with `*` may be varargs/handlers/properties - evaluator interprets
* The `*` prefix in `*rest`, `*get`, `*age`, `*handle`, `*perform` is just part of the atom name
* Parser sees these as regular atoms, evaluator assigns meaning
* Abstract marker `?` is just an atom to parser, evaluator interprets as hole in struct context
* String prefixes like `s`, `sql`, `regex` are macro invocations via head-graft, not parser configuration

**Collection triggers:**
* `#section` — Configures execution collection (trigger `:`, materialize `{}`)
* `#structure` — Configures struct delimiters (no trigger, materialize `[]`)
* `#effect` — Configures effect collection (trigger `!`, materialize `{}`)
* `#symbolic` — Configures symbolic collection (trigger `§`, materialize `⟨⟩`)

All triggers must be spaced (whitespace on both sides) to activate collection mode. When followed by newline, creates block section (cmdfix mode). When followed by content, creates inline section (juxtfix mode).

**Delimiter contexts and principal operations:**
* `()` — Application context (cmdfix mode)
* `[]` — Struct context (collection/binding)
* `{}` — Block context (sequential execution, cmdfix per line)
* `〚〛` — Array context (indexed collection)
* `⟨⟩` — Symbolic context (mathematical expressions)
* `⌊⌋` — Binary context (bit patterns)

**Note on synthesized lists:** When the parser creates lists during transformations, it uses appropriate delimiters based on context: transformations that create function applications use delimiters from `#apply`, while materialized sections use delimiters from `#section.materialize`, materialized structures use delimiters from `#structure.materialize`, materialized effects use delimiters from `#effect.materialize`, and materialized symbolic expressions use delimiters from `#symbolic.materialize`.

## How Configuration Affects Parsing

The configuration directives directly control the parser's mechanical behavior. When the parser encounters a character, it consults the configuration to determine whether it's a delimiter, transformer, glue transformer, or plain character. This lookup drives all parsing decisions.

For example, when the parser sees `:` with no preceding whitespace, it checks if it's configured as a suffix glue transformer. If so, it triggers the glue transformation mechanism. When it sees `~>` with surrounding whitespace, it checks if it's an associative transformer and later processes it during buffer analysis. When it sees `?` as an atom, it marks it as a potential abstract marker for the evaluator. When it sees `$` as a prefix, it prevents cmdfix application.

## Character Processing

### Shebang

If first two characters are `#!`, entire first line is treated as comment. Not configurable, applies regardless of directive/comment settings.

### Comments

**Start:** `<C> ` where `<C>` is configured prefix followed by single space
**Range:** from start to newline (exclusive)
**Effect:** discarded before parsing

Comments do not break glue operations:
```glisp
x:: # comment
  Type
↦ (:: x Type)

&data # comment
  |> process
↦ (|> (& data) process)
```

### Whitespace and Separators

* **Whitespace** — spaces, tabs, newlines separate datums
* **Tabs** — forbidden in leading indentation
* **Separators** — characters in `#separator` (default: `,`) act like whitespace, terminating values and constructs
* **Sequence markers** — characters in `#sequence` (default: `;`) create sequences and force cmdfix application

### Semicolon Universal Behavior

The semicolon creates sequences and forces cmdfix application everywhere:
```glisp
[x: (a; b; c)]       # ↦ [(: x {(a) (b) (c)})]
〚a; b; c〛            # ↦ 〚{(a) (b) (c)}〛
{a; b; c}            # ↦ {(a) (b) (c)}
x : a; b; c          # ↦ (: x {(a) (b) (c)})
```

Sequences evaluate to their last result, but the parser preserves the full structure for homoiconicity.

### Strings

Three core string types with configurable delimiters:

**Escaped strings** — Process escape sequences and interpolate by default
- Form: `"text «var»\n"`
- Escapes: `\n`, `\t`, `\\`
- Interpolation: `«expr»` evaluates expr
- Escape interpolation: `$$` becomes literal `$`
- Default delimiter: `"..."`

**Raw strings** — Literal content, no interpolation by default
- Form: `` `text «var»\n` ``
- Everything literal, including `\n` and `«var»`
- Escape delimiter by doubling: ``` `` ```
- Default delimiter: `` `...` ``

**Binary strings** — Bit-level patterns
- Form: `⌊version:4 ihl:4⌋`
- For binary pattern matching
- Default delimiter: `⌊...⌋`

**String processors** — Any prefix creates a processor macro via head-graft:
```glisp
# String processor as macro invocation via head-graft
sql`SELECT * FROM «table»`      # SQL processor on raw string
s`raw text with «interpolation»` # Interpolation processor on raw
regex"pattern «var»+"            # Regex processor on escaped
html`<div>«content»</div>`       # HTML processor

# The prefix is glued to the string opening via head-graft
f"Hello «name»"    ↦ (f "Hello «name»")
s`Path: «path»`    ↦ (s `Path: «path»`)
```

### String Capture

The `=` suffix glue (no space before) captures everything until newline or until dedent:

```glisp
# Configuration file syntax
DATABASE_URL= postgresql://localhost:5432/myapp
API_KEY= sk-«ENV_PREFIX»-1234567890
PATH= /usr/local/bin:«HOME»/bin

# Parser produces
(= DATABASE_URL "postgresql://localhost:5432/myapp")
(= API_KEY "sk-«ENV_PREFIX»-1234567890")  # Will interpolate
(= PATH "/usr/local/bin:«HOME»/bin")      # Will interpolate

# Different from spaced = for mutation
x = 42              # Spaced: mutation/binding

# Glued: String Capture binding
x= value until eol

# Glued: String Capture binding (multi-line)
x=
  value until dedent
  second line of text
  last line of text
```

### Directives

Form: `<D>datum` where `<D>` is directive prefix (default `#`)
Prefix glued to following datum. May alter parsing behavior by scope.

### Abstract Markers

The `?` character is recognized as an abstract marker when appearing as an atom in struct contexts:

```glisp
Drawable: [
  draw: ?           # Abstract entry - must be implemented
  bounds: [0 0 0 0] # Concrete entry - has default
]
```

The parser treats `?` as a regular atom. The evaluator interprets it as an abstract marker only within struct contexts.

### Binary Patterns

Binary patterns use `⌊...⌋` delimiters for bit-level matching and construction. The parser mechanically applies the same transformation rules inside:

```glisp
⌊version:4 ihl:4 tos:8 length:16⌋  # Bit pattern with named entries
# Parses to: ⌊(: version 4) (: ihl 4) (: tos 8) (: length 16)⌋

⌊1:1 0:3 data:4⌋                   # Mixed literal/entry pattern
# Parses to: ⌊(: 1 1) (: 0 3) (: data 4)⌋
```

### TOP

The source body (TOP) is a section. Follows standard section mechanics with cmdfix mode for each top-level line.

### System Atom Patterns

System patterns for file paths and URLs are recognized through simple pattern matching. These patterns are always active and cannot be disabled.

**Pattern Recognition:**

When the parser encounters these character sequences, it enters system atom mode:
* `./` — Current directory prefix
* `../` — Parent directory prefix  
* `://` — URL-like pattern (anywhere in atom)

**Collection Rule:**

Once a system pattern is detected, the parser:
1. Collects all characters until whitespace (space, tab, newline)
2. Ignores all configured transformers during collection
3. Returns the complete sequence as a single atom

**Examples:**
```glisp
./tmp/file.txt          # Single atom: "./tmp/file.txt"
../../../parent.json    # Single atom: "../../../parent.json"
https://api.com/v1      # Single atom: "https://api.com/v1"
file:///absolute/path   # Single atom: "file:///absolute/path"
custom://protocol       # Single atom: "custom://protocol"

# Without system pattern - normal transformer rules apply
obj.field              # Navigation: (. obj field)
obj..method            # Cascade: (.. obj method)
key:value              # Pair: (: key value)
data~>stream           # Stream: (~> data stream)
```

**Precedence:**

System patterns are recognized before:
1. Glue transformers
2. Configured transformers  
3. Normal atom collection

This ensures filesystem and network paths remain intact regardless of configuration.---

# Part IV: Syntactic Patterns

## Command-Line Style

Command-line syntax emerges from cmdfix application in block sections. Each line becomes a command with zero-argument functions automatically applied:

```glisp
# Block section (cmdfix mode)
x :
  ls                   # → (ls)
  ls -la               # → (ls -la)
  pwd                  # → (pwd)
  echo "hello"         # → (echo "hello")
  
# With reference prevention
x :
  $filter              # → filter (reference)
  map $add data        # → (map add data)
```

## Functional Style

Functional programming patterns emerge from associative transformers and lambda syntax. The same mechanical rules that handle commands also handle function composition and pipelines.

```glisp
# Lambda with arrow (struct parameters only)
[x y] => x + y
# Buffer processing creates: (=> [x y] (+ x y))

# Pipeline with inline section (juxtfix)
data |> validate |> save
# Left-associative: (|> (|> data validate) save)

# Pipeline with block section
data |>
  validate
  log("processing")
|> save
# Section creation: (|> (|> data {(validate) (log "processing")}) save)

# Function composition
h <| g <| f <| x
# Right-associative: (<| h (<| g (<| f x)))
```

## Object-Oriented Style

Method chaining and entry access emerge from the navigation glue transformer and head-graft patterns. The parser doesn't understand objects or methods - it just applies mechanical transformations.

```glisp
# Navigation chains
obj.field.method()
# Glue creates: (. obj field)
# Then: (. (. obj field) method)
# Head-graft: ((. (. obj field) method))

# Cascade for mutations
widget..width: 100..height: 200
# Creates: (.. (.. widget (: width 100)) (: height 200))
# Returns original widget after mutations
```

## Data Structure Style

Structs support both positional and named entries, unifying tuples and records:

```glisp
# Positional struct
[10 20 30]           # → [10 20 30] with _0:10 _1:20 _2:30

# Named struct
[name:"Alice" age:30] # → [(: name "Alice") (: age 30)]

# Mixed struct
[10 y:20 30]         # → [10 (: y 20) 30] with _0:10 y:20 _2:30

# Nested structs
config: [
  server: [host:"localhost" port:8080]
  database: [url:"postgres://..." pool:10]
]

# Abstract structs with holes
Drawable: [
  draw: ?           # Abstract entry
  bounds: [0 0 0 0] # Concrete entry
]
# Parsed: [(: draw ?) (: bounds [0 0 0 0])]

# Rest collectors
[x y *rest]
# Parsed: [x y *rest]
# *rest is just an atom, evaluator interprets as rest collector
```

## Symbolic Mathematics Style

Mathematical expressions with `§` enable natural notation (details of math parsing to be specified):

```glisp
# Direct symbolic expressions
⟨x² + 2x + 1⟩              # Direct symbolic notation

# Triggered symbolic expressions  
§ x²+2x+1                  # Math mode trigger
# Materializes to: ⟨...⟩

# Inline vs block (follows section rules)
formula : § x² + 2x + 1    # Inline math
formula : §                # Block math
  x² + 2x + 1
```

## Configuration File Style

Line capture with `=` enables natural configuration:

```glisp
# Environment variables style
DATABASE_URL= postgresql://localhost:5432/myapp
API_KEY= sk-1234567890abcdef
PATH= /usr/local/bin:«HOME»/bin

# Mixed with normal GLISP
port: 8080                 # Normal binding
host= localhost            # Line capture
features: 〚auth cache〛     # Normal array

# Multi-line capture
config=
  server: production
  timeout: 30
  retries: 3
```

## Memory Management Style

Memory marks emerge from prefix glue transformers:

```glisp
# Ownership transfer
&data |> process |> &result

# Reference counting
share&expensive_obj |> multiple_consumers

# Temporary borrowing
borrow&resource |> read_only_operation

# Manual management
acquire&buffer(1024) |> process |> release&buffer
```

## Reactive Stream Style

Reactive programming emerges from stream transformers and channel operations:

```glisp
# Stream transformations
clicks ~> throttle(300) ~> map(get_position) ~> update_ui

# Channel operations
input_channel <~> output_channel

# Async operations with sections
async val fetch_data: [id] =>
  val user: <- fetch_user(id)
  val posts: <- fetch_posts(user.id)
  [user:user posts:posts]
```

## Control Structures

Control structures use sibling grouping and section triggers to create indentation-based syntax without alternative parsing modes.

```glisp
# If-else with sibling grouping
if x > 0 :
  print("positive")
elseif x < 0 :
  print("negative")
else :
  print("zero")

# Try-catch-finally
try :
  val result: risky_operation()
  process(result)
catch e :
  log_error(e)
  default_value
finally :
  cleanup()

# Mechanical process:
# 1. "if"/"try" triggers sibling collection
# 2. Section after : becomes condition/body
# 3. Parser uses near-by short-range forces for siblings
# 4. Groups into structured control flow
```

## Pattern Matching with Guards

Pattern matching supports guard conditions and binary patterns:

```glisp
# Guards on patterns
match value :
  [x y] where x > y : "descending"
  Some[x] where x > 0 : "positive"
  Person[age:a] where a >= 18 : "adult"

# Binary pattern matching
match packet :
  ⌊0x45 len:16 rest:binary⌋ : parse_ipv4(len, rest)
  ⌊version:4 data:binary⌋ where version == 6 : parse_ipv6(data)
```

## Declaration Keywords and Parsing Context

Declaration keywords (`val`, `var`, `rec`, `export`, `async`, `arena`) do not create special parsing contexts or disable mechanical rules:

```glisp
val f: [x] => x + 1      # Explicit lambda binding
↦ (: (val f) (=> [x] (+ x 1)))

val f:[x] => x + 1       # Same (: precedence over head-graft)
↦ (: (val f) (=> [x] (+ x 1)))

# Async declarations (async before val)
async val fetch: [url] => <- http_get(url)
↦ (: (async (val fetch)) (=> [url] (<- (http_get url))))

# Sugar form: async alone implies val
async fetch: [url] => <- http_get(url)
↦ (: (async (val fetch)) (=> [url] (<- (http_get url))))
```

The parser treats declaration keywords as regular atoms that happen to appear in binding patterns. All mechanical rules continue to apply.

## Binding Contexts

Binding behavior depends on context:

**In structs `[]` (data definition):**
```glisp
[
  name: "Alice"        # Default binding
  val id: 123          # Explicitly immutable
  var count: 0         # Explicitly mutable
  path= /usr/local     # String capture binding
  host = "localhost"   # Alternative binding syntax
]
```
Only mutability matters - no shadowing in data structures.

**In blocks `{}` (execution context):**
```glisp
{
  val x: 10            # Immutable binding (new)
  var y: 20            # Mutable binding (new)
  val x: 30            # Shadows previous x (explicit)
  var y: 40            # Shadows previous y (explicit)
  
  x: 50                # ERROR: mutation of immutable
  y: 60                # Mutation of existing y
  y = 70               # Alternative mutation syntax
}
```
Explicit `val`/`var` creates new bindings (can shadow). Plain `:` or `=` always attempts mutation.

---

# Part V: Examples

## Complete Parsing Trace

Let's trace through a complete example to see how all the mechanical pieces work together:

```glisp
async val fetch_user: [id] =>
  val user: <- api.get(s"/users/«id»")
  if user.active :
    user
  else :
    error("User inactive")
```

The parser begins in the TOP section (cmdfix mode). It collects `async` and `val` as declaration keywords, then `fetch_user`. The `:` suffix glue transformer triggers, creating `(: (async (val fetch_user)) ...)`.

The `[id]` struct is parsed normally. The `=>` associative transformer creates a lambda, so the parser expects a body section. Since `=>` is followed by newline, a block section is created (cmdfix mode).

In the lambda body, the parser collects `val` and `user`. The `:` suffix glue transformer triggers, creating `(: (val user) ...)`. Then `<-` as an associative transformer combines with the navigation pattern `api.get(...)` where the head-graft makes `s"/users/«id»"` an argument. The string processor `s` is head-grafted with the string.

The `if` triggers sibling grouping, creating conditional sections. Each section follows normal boundary rules - the condition is inline (juxtfix), the bodies are blocks (cmdfix).

The final AST demonstrates how async operations, monadic extraction, navigation, string interpolation, and control flow all emerge from the same mechanical parsing rules.

## Mode Switching Example

This example shows cmdfix/juxtfix mode switching:

```glisp
# Block section (cmdfix by default)
process :
  validate            # cmdfix → (validate)
  $transform          # $ prevents → transform
  $filter pred        # → (filter pred)
  log; save           # ; forces cmdfix → {(log) (save)}
  
# Inline section (juxtfix by default)  
x : filter pred      # juxtfix → (filter pred)
x : filter           # juxtfix → filter (reference)
x : filter; log      # ; forces cmdfix → {(filter) (log)}
```

## Multi-Paradigm Program

GLISP's mechanical parsing rules allow different paradigms to coexist naturally in the same program:

```glisp
# Configuration style file processing
FILES_DIR= ./data/text_files
OUTPUT_PATH= «HOME»/processed

# Command-line style (block section)
system :
  mkdir -p "«OUTPUT_PATH»"
  ls "«FILES_DIR»/*.txt"

# Functional pipeline with memory optimization
val processed: &files 
  |> map(f => read_file(f))
  |> filter(content => content.contains("TODO"))
  |> &filtered_data
  |> map(content => extract_todos(content))

# Object-oriented manipulation
val report: Report.new()
  ..title: "TODO Items"
  ..add_all(processed)
  ..format()

# Direct symbolic expressions
val formula: ⟨x² + 2x + 1⟩
val derivative: § ∂formula/∂x

# Handler for I/O operations
with_handler [
  *write: [file data] => safe_write(file, data)
  *log: [msg] => append_log(msg)
] :
  save_report(report)

# Reactive stream for monitoring
file_changes ~> 
  debounce(500) ~> 
  filter(is_text_file) ~> 
  trigger_reprocess

# Abstract struct for extensibility
Processor: [
  validate: ?
  transform: ?
  output: ?
]

# Pattern matching with guards
match save_result :
  Ok[path] where file_exists(path) : 
    log(s"Saved to: «path»")
  Err[e] where is_io_error(e) : 
    retry_save()
  * : 
    fatal_error("Unknown save result")

# Data structure with mixed entries
summary: [
  files.length         # Positional entry _0
  todos: processed.flatten().length
  saved: path.or("failed")
]

# Arena for temporary allocations
arena request_processing(megabyte) :
  temp_buffer: alloc(large_size)
  result: process_with_buffer(temp_buffer, &processed)
  copy&result  # Copy before arena cleanup
```

Each style emerges from the same mechanical rules - no exceptional modes or complex state machines. The parser consistently applies its pattern detection and transformation rules, creating a uniform AST that the evaluator can interpret with appropriate semantics for each construct type.---

# Part VI: Implementation Guidance

## Building Your Own Parser

To implement a GLISP parser, start with the two recursive functions at the core. Your `parse_atom` function should collect characters until hitting a boundary, check for glue patterns (including memory marks, line capture, and the `$` prefix), check for head-graft, and return an atom or recurse into list parsing. Your `parse_list` function should process items until reaching its termination condition, calling `parse_atom` for non-delimiters and recursing for nested lists.

The whitespace consumer should track newlines, indentation, and any context markers, returning this information to guide parsing decisions. This information determines whether newlines are boundaries or just spacing, whether you're in an indented block, whether zero-whitespace patterns like grafts can occur, whether special contexts are active, and crucially, whether the next content after a trigger should create a block (cmdfix) or inline (juxtfix) section.

Boundary handling should follow the uniform pattern: close the current buffer, apply mode-specific rules (cmdfix vs juxtfix), and then follow the boundary's specific continuation rule. Semicolons create sequences and force cmdfix, newlines depend on context, section triggers open child sections (block if followed by newline, inline otherwise), effect triggers follow the same pattern, symbolic triggers switch to math parsing, and closing delimiters return to the parent context.

## Mode Management Implementation

Your parser needs to track the current application mode:

```
Main Parser State
├── Current Mode (cmdfix/juxtfix)
├── Section Stack (track nested sections)
├── Buffer (atoms being collected)
└── Transformer Detection

Mode Rules:
- Block sections: cmdfix per line
- Inline sections: juxtfix
- () delimiters: cmdfix
- Other delimiters: collection only
- $: prevents cmdfix
- ;: forces cmdfix
```

## Suspension Modes Implementation

Your parser needs multiple sub-parsers for different suspension modes:

```
Main Parser
├── String Parser (for "...")      # Interpolating strings
├── Raw Parser (for `...`)         # Literal strings
├── Mathematical Parser (for §...) # Mathematical notation (deferred)
├── Line Capture (for x= ...)      # Configuration lines
└── Standard Parser (everything else)
```

Each suspension mode has its own rules but produces standard AST structures for the evaluator.

## Testing Your Implementation

Test your parser incrementally, starting with simple cases and building complexity. Begin with basic atoms and lists, verifying that delimiters are preserved. Add glue transformers, checking that `x:42` becomes `(: x 42)`, `data~>stream` becomes `(~> data stream)`, `&data` becomes `(& data)`, `key= value` becomes `(: key "value")`, and `$filter` remains as `filter`. 

Test mode switching carefully:
- Verify block sections apply cmdfix per line
- Check inline sections maintain juxtfix
- Ensure `;` forces cmdfix in any context
- Confirm `$` prevents cmdfix application

Implement grafts, ensuring `f[x]` becomes `(f [x])`, `f(x)` becomes `(f x)`, and `async{body}` becomes `(async {body})`. Add transformers, verifying left-folding for infix and proper associativity for directional transformers.

Test boundary handling carefully. Verify that newlines create item boundaries in sections but act as whitespace in delimited lists. Check that semicolons consistently create sequences and force cmdfix. Ensure section triggers properly create block or inline sections based on what follows. Verify that effect and symbolic triggers follow the same pattern.

Edge cases to verify include EOF after glue characters (should error), mixing transformers with different precedence rules, deeply nested structures with mixed delimiters, abstract struct parsing with `?` markers in `[]` contexts, binary pattern parsing with mechanical `:` transformation, memory mark parsing with all prefix forms, line capture with interpolation, cmdfix/juxtfix mode transitions, recovery from parse errors at section boundaries, and proper precedence between suffix glue and head-graft.

## Performance Considerations

The streaming nature of GLISP parsing enables efficient implementation. You never need to hold the entire source in memory - just the current section's contents. The local decision-making means you can parse in a single pass without backtracking.

For optimization, consider caching configuration lookups since they're consulted frequently. Use efficient string building for atom collection rather than concatenation. Track application mode efficiently without excessive state. Implement section materialization lazily when possible. Consider parallel parsing of independent sections in large files. Handle mode switching with minimal overhead.

---

# Part VII: Language Evolution

## Design Principles

GLISP's design follows several key principles that guide its evolution. **Mechanical simplicity** means the parser should remain a simple stream processor applying local transformations. New features should emerge from configuration rather than parser complexity. **Syntactic flexibility** allows multiple programming styles to coexist through the same mechanical rules. **Semantic uniformity** ensures that similar-looking constructs behave similarly regardless of syntactic style. **Modal consistency** means cmdfix and juxtfix modes provide predictable behavior across all contexts.

## Future Directions

Several areas remain open for exploration and standardization. The mathematical expression system (`§`) needs full specification of its parsing rules. The reserved pattern `val f [x]: body` awaits design for potential generic features. Memory management strategies could be extended. Reactive stream operations could support more temporal patterns. The binary pattern system could support more protocol types.

The configuration system could be extended while maintaining backward compatibility. Advanced optimization strategies could be developed while preserving semantic clarity. The cmdfix/juxtfix distinction provides a foundation for further syntactic innovations.

## Stability Guarantees

The core parsing algorithm is stable and won't change. The mechanical rules for boundaries, glue, grafts, sections, and patterns are fixed. The cmdfix/juxtfix distinction is fundamental and stable. The default configuration may evolve, but existing configurations will continue to work. The AST structure is stable - existing tools can rely on its shape.

The mode switching mechanism (`;` and `$`) provides a stable foundation for controlling application behavior. The positional struct system provides a stable foundation for data structures. The memory mark system provides a stable foundation for ownership and resource management. The stream transformer system provides a stable foundation for reactive programming patterns.

---

# Appendix A: Core Syntax Reference

## Sections

Sections are undelimited lists with specific mechanics. Section behavior depends on what follows the trigger:
- **Trigger + newline** → Block section (cmdfix mode per line)
- **Trigger + content** → Inline section (juxtfix mode)

Each section collects items and materializes based on simple rules. Singleton sections collapse, multi-element sections wrap with materialize delimiters.

## Structures

Structures are created with `[]` delimiters. They support:
- **Positional entries**: `[10 20 30]` → `_0:10 _1:20 _2:30`
- **Named entries**: `[x:10 y:20]`
- **Mixed entries**: `[10 y:20 30]` → `_0:10 y:20 _2:30`
- **Abstract markers**: `[draw:? bounds:[0 0]]`

## Symbolic Expressions

Symbolic expressions use `⟨⟩` delimiters or `§` trigger:
```glisp
⟨x² + 2x + 1⟩                    # Direct symbolic
§ x² + 2x + 1                    # Triggered symbolic
```

## Application Modes

**Cmdfix (Command Application):**
```glisp
print              # → (print)
print x y          # → (print x y)
$filter            # → filter (prevent application)
```

**Juxtfix (Juxtaposition Application):**
```glisp
print              # → print (reference)
print x y          # → (print x y)
print; save        # → {(print) (save)} (force cmdfix)
```

## Glue Transformers

### Configuration

Glue transformers attach directly to atoms without spaces. Prefix glue includes quotes, meta markers, memory marks, and the `$` prefix. Suffix glue includes navigation, cascade, pairs, tags, streams, channels, line capture.

### No Symbol Collision

The same character can serve different syntactic roles based on whitespace context without ambiguity:

**Multiplication `*` vs Rest collector:**
```glisp
x * y         # Spaced → (* x y)
[x *rest]     # Glued → *rest is atom
```

**Assignment `=` vs Line capture:**
```glisp
x = 42        # Spaced → (= x 42)
path= /usr    # Glued → (: path "/usr")
```

## Grafts

### Head-Graft (HG)

Pattern: `atom[...]`, `atom{...}`, `atom(...)`, etc.
Transform: Atom becomes head of following list

```glisp
f(x)         ↦ (f x)           # Applicative
f[x]         ↦ (f [x])         # Preserves []
f{x}         ↦ (f {x})         # Preserves {}
```

### Tail-Graft (TG)

Grafts chain when closing delimiter touches opening delimiter:
```glisp
f(x){y}      ↦ (f x {y})        # Tail-graft
f[x]{y}{z}   ↦ (f [x] {y} {z})  # Multiple tail-grafts
```

## Precedence Rules

1. **Suffix glue** (highest - checks first)
2. **Head-graft** (checks if no glue)
3. **Regular parsing** (default)

Example:
```glisp
val f:[x] => body    # : takes precedence → (: (val f) (=> [x] body))
val f[x]: body       # Reserved pattern (future feature)
```

## Binary Patterns

Lists with delimiter `⌊⌋` are binary patterns with mechanical `:` transformation:

```glisp
⌊version:4 ihl:4⌋    # → ⌊(: version 4) (: ihl 4)⌋
⌊1:1 0:3 data:4⌋     # → ⌊(: 1 1) (: 0 3) (: data 4)⌋
```

## Memory Operations

Memory operations use prefix glue transformers:

```glisp
&data |> process     ↦ (|> (& data) process)
share&expensive      ↦ (share& expensive)
borrow&resource      ↦ (borrow& resource)
```

## String Processing

String processors use head-graft:

```glisp
s"Hello «name»"      ↦ (s "Hello «name»")
sql`SELECT * FROM t` ↦ (sql `SELECT * FROM t`)
```

---

# Appendix B: Quick Reference

## Mode Contexts

```glisp
# Block sections (cmdfix)
x :
  print              # → (print)
  save               # → (save)

# Inline sections (juxtfix)
x : print save       # → (print save)
x : print            # → print

# Parentheses (cmdfix)
(print)              # → (print)
(print x)            # → (print x)

# Other delimiters (collection)
[f x y]              # → [f x y] (no application)
〚f x y〛              # → 〚f x y〛 (no application)
```

## Mode Switching

```glisp
# Semicolon forces cmdfix
x : a; b; c          # → {(a) (b) (c)}
[x: (a; b)]          # → [(: x {(a) (b)})]

# Dollar prevents cmdfix
x :
  $filter            # → filter
  $filter data       # → (filter data)
```

## Parsing Transformations

```glisp
# Glue transformers (attached)
x:42          ↦ (: x 42)
obj.field     ↦ (. obj field)
&data         ↦ (& data)
$filter       ↦ filter

# Grafts (zero whitespace)
f(x)          ↦ (f x)
f[x]{y}       ↦ (f [x] {y})

# Transformers (spaced)
a + b * c     ↦ (* (+ a b) c)
x |> f |> g   ↦ (|> (|> x f) g)

# Sections
if p : body   ↦ (if p {body})

# Sequences
x; y; z       ↦ {(x) (y) (z)}
```

## Universal Section Semantics & Parser Invariants

**When a section‑creating transformer** (e.g., `:` or `!`) **is encountered**:
- **Followed by newline** → **block section** (cmdfix per line).
- **Not followed by newline** (i.e., followed by content on the same line) → **inline section** (juxtfix).
- **Group split on spaced `:` (same head)**: inside an **inline** section, a spaced ` : ` closes the current **argument group** and starts a new group for the **same head**. The final AST is **one** section datum `(head group1 group2 …)`. If the `:` is followed by **newline**, the new group is a **block** (cmdfix per line). The `:` transformer never appears in the AST.

This rule is **context‑agnostic**: the resulting section datum is inserted **as‑is** into whatever context it appears in (struct, array, symbolic, block, or top‑level). No special cases.

**Examples**
```glisp
# Basic inline vs binding
name : value
↦ (name value)

name: value
↦ (: name value)

# Inline ':' splits argument groups for the same head
config : fast : safe
↦ (config fast safe)

# Block group via ':' followed by newline
if x == 1 :
  print "ok"
↦ (if (== x 1) {(print "ok")})
```

### Entry‑Block Precedence Note

- `name:[ … ]` **and** `name: [ … ]` both parse as `(: name [ … ])`. `:` opens the section; `[` is the first inline datum (a materializer). There is **no head‑graft** in this pattern.
- A line break **after `[`** is allowed; a newline **after `:`** starts a **block** instead (per universal section rules).

**Examples**
```glisp
# Entry‑Block (multiline)
config:[
  mode: "fast"
  retries: 3
]
↦ (: config [(: mode "fast") (: retries 3)])

# Entry‑Block (inline)
config: [mode:"fast" retries:3]
↦ (: config [(: mode "fast") (: retries 3)])
```

---
*End of GLISP — Parser Description*