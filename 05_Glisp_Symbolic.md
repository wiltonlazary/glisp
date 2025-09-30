# GLISP — Symbolic (Symbolic Computation Specification)

> **Authority:** This document is the authoritative technical description. No abstractions or proposals beyond what is written here.

---

## 0. Design Intent (Short)

Symbolic math in GLISP is a **suspension mode** like strings/raw strings. The **collector** is initiated with `§` (U+00A7) and materialized as a **symbolic container** using the angle brackets **⟨…⟩**. Inside this mode we parse a compact math surface (ASCII + Unicode) into a **plain, data‑first AST**. That AST integrates with GLISP’s normal struct transformations: pattern matching, arenas/memory, streams, handlers, and async evaluation.

Non‑goals: inventing a new CAS or hidden heuristics. GLISP provides a clean front and backplane for best‑of‑breed engines (SymPy, Symbolics.jl, etc.) with deterministic syntax and minimal “spooky action.”

---

## 1. Surface, Materializer, Round‑Trip

### 1.1 Triggers and Delimiters
- **Trigger**: `§` (spaced or followed by a math token) enters **math collection mode**.
- **Materializer**: the collected expression is materialized as `⟨…⟩` (U+27E8/U+27E9).  
- **Global bracket set**: Add ⟨⟩ to the language **bracket set** so printers and parsers can round‑trip:
  ```glisp
  #lang.bracket += ["⟨⟩"]  // one‑time config in 02_Lang
  ```

### 1.2 Deterministic Round‑Trip
- For any `E`, `parse(print(E)) == E` under the same config.  
- Unicode sugar normalizes to canonical AST (see §3 and §4). Pretty‑printer may emit Unicode by default and ASCII when `printer.ascii=true`.

### 1.3 Collection Lifecycle
1) Encounter `§` → switch to math mode; 2) Collect math surface; 3) Parse to symbolic AST; 4) Materialize as `⟨AST⟩` (no evaluation); 5) Return container value (usable in GLISP like any other struct).

---

## 2. Sub‑Grammar (Math Mode)

**Lexical classes inside `§ …`** (no impact on outer GLISP syntax):

- **NAME**: identifiers including ASCII and Greek letters. May include **primes** (`x'`, `x''`) and **subscripts/indexes** via `_` with letters/digits (e.g., `x_0`, `A_ij`).  
- **NUMBER**: integers, rationals `p/q`, decimals (inexact).  
- **CONST**: `π e i ∞`.  
- **FUNCAPP**: application with parentheses, `f(x)`.  
- **JUXTAP**: implicit multiplication (e.g., `3x`, `xy`, `3(x+1)`).  
- **POW**: `^` and superscripts (`x²`, `sin²x`).  
- **BARS**: absolute and norms (`|z|`, `‖v‖`).  
- **ASCII ops**: `^ * / + - <= >= < > == != && ||`.  
- **Unicode ops**: `∇ ∂ ∫ Σ Π × ÷ ≤ ≥ ≠ ≈ ∧ ∨`.

**Juxtaposition vs application** (unambiguous):
- `f(x)` is application.  
- `a(b)` is application if `a` is a function symbol.  
- `3(x+1)` and `xy` are multiplication.  
- `sin²x` ≡ `(sin x)^2` (also accept `sin^2(x)`).

**Grouping**: `()`, `[]`, `{}`, and `⟨⟩` all nest normally (math content uses normal GLISP pairs).

---

## 3. Operators & Precedence (Highest → Lowest)

1. **Exponent**: `^`, superscripts (`²`, `³`, …) → normalize to `^` (right‑associative).  
2. **Unary**: `+x`, `-x` (bind tighter than `*` and `/`).  
3. **Multiply/Divide**: `* / · × ÷` (left‑associative).  
4. **Add/Subtract**: `+ -` (left‑associative).  
5. **Relations**: `== ≠ ≤ ≥ < > ≈` (non‑associative; `a<b<c` parses to `and(a<b, b<c)`).  
6. **Logic**: `∧ ∨ && ||` (left‑associative).  
7. **Application**: `f(x)` binds tighter than binary ops.  
8. **Juxtaposition**: lowers to explicit `*` during parse.

---

## 4. Canonicalization (Names, Indices, Primes)

- `x'` → `prime(x,1)`, `x''` → `prime(x,2)`.  
- Subscripts become indices: `x_0 → x[0]`, `A_ij → A[i,j]`.  
- Greek subscripts normalize identically: `λₖ → lambda[k]` (printer can use Unicode forms).

**Constants** remain symbolic until numeric context: `{π, e, i, ∞}`.

---

## 5. Numeric Policy (Exactness)

- **Exact**: integers; rationals `p/q` normalized to gcd with positive denominator.  
- **Inexact**: decimals carry precision metadata.  
- **Constants**: symbolic; resolved by backends in numeric contexts or on explicit request (`evaluate` with precision).

---

## 6. Canonical AST Mapping (Unicode & ASCII Sugar)

Every surface form maps to a single canonical AST node shape:

| Surface form                         | Canonical AST                                  |
|-------------------------------------|------------------------------------------------|
| `∫ f(x) dx`                         | `(integral f x)`                               |
| `∫_a^b f(x) dx`                     | `(integral f x a b)`                           |
| `Σᵢ₌₁ⁿ g(i)` / `sum(i,1,n,g(i))`    | `(sum i 1 n (g i))`                            |
| `Πᵢ₌₁ⁿ g(i)` / `prod(i,1,n,g(i))`   | `(prod i 1 n (g i))`                           |
| `lim_{x→a} f(x)`                    | `(limit f x a)`                                |
| `∂f/∂x` / `d/dx f`                  | `(diff f x 1)`                                 |
| `∂²f/∂x∂y`                           | `(diff f [x y] [1 1])`                         |
| `|z|` / `abs(z)`                    | `(abs z)`                                      |
| `‖v‖` / `norm(v)`                   | `(norm v)`                                     |
| `∇·F` / `div(F)`                    | `(div F)`                                      |
| `∇×F` / `curl(F)`                   | `(curl F)`                                     |

Printers MUST emit Unicode by default and provide ASCII opt‑out. Both inputs normalize to the same AST; round‑trip is preserved.

---

## 7. Assumptions Model

- Each `SymbolicExpr` carries `assumptions: [ … ]` (a set).  
- `with_assumptions S : E` sets `E.assumptions = close(current ∪ S)`; `close` performs trivial closure (e.g., `x>0 → x≠0`).  
- Rewrites MUST preserve attached assumptions; they MAY strengthen them.  
- Conflicts or insufficiency yield `UnknownUnderAssumptions`.  
- Common atoms: `x∈ℝ`, `x∈ℂ`, `x>0`, `n∈ℕ`, `A≻0` (pos‑def), domain tags `ℝ⁺` etc.

---

## 8. Normal Form (NF) & Simplification Modes

**Structural NF (guaranteed):**
- Commutative ops `(+ * ∧ ∨)`: arguments sorted by a stable ordering; associative flattening.
- Rational normalization: `gcd(num,den)`, `den>0`.
- Negation normalization: `(-1)*x → -x`; `a+(-b) → a-b`.
- Powers: `(x^0 → 1)`, `(x^1 → x)`, `(a^m)^n → a^(m*n)`.
- Relation chains: `a<b<c → and(a<b, b<c)`.

**Algebraic NF (mode‑dependent):**
- `mode=none`: only structural NF.  
- `mode=basic` (default): identities safe under all domains (e.g., `a+0→a`, `a*1→a`, `a-a→0`, `a/a→1` if `a≠0` is **not** assumed → leave as `(if a≠0 then 1 else Unknown)`; printer may keep `a/a`).  
- `mode=full`: aggressive identities allowed under assumptions (e.g., `|x|→x` if `x>0`).

**Note**: Algebra that changes domain requirements MUST consult assumptions.

---

## 9. Evaluator Configuration & Limits (Guardrails)

Config object (names normative; values adjustable by user/app):

```glisp
#symbolic_eval += {
  "mode": "basic",          // none | basic | full
  "max_terms": 200000,
  "max_degree": 32,
  "series_max_order": 128,
  "timeout_ms": 2000,
  "expand_policy": "on_demand"  // never | on_demand | eager
}
```

Explosion points (implementations MUST respect limits): binomial expansion, Gröbner bases, large polynomial gcds, high‑order series, non‑linear solve, eigen decompositions of symbolic matrices.

---

## 10. Backend Contract

GLISP is engine‑agnostic; backends MUST implement at least the **Core** set. Extra features are optional and MUST be advertised via flags.

**Core** (required):  
- algebra `(+ − * / ^)`, `neg`, `substitute`, `simplify` (mode‑aware),  
- `diff`, `integral` (indef/def), `limit`, `solve` (algebraic),  
- linear algebra on dense matrices: `det`, `inverse`, `rank`, `eigen` (symbolic permitted to remain unevaluated).

**Optional flags**:  
- `grobner`, `series`, `ode_solve`, `pde_solve`, `assumptions_native`, `complex_analysis`.

**Failure surface**: missing op returns `Unsupported(op, …)` **as a node** (non‑fatal); the symbolic container remains valid and printable.

---

## 11. Error Model (Scoped to ⟨…⟩)

- `ParseError[math]`: localized to § span; messages use math tokens.  
- `DomainError`: e.g., `log(−1)` while `x∈ℝ`; suggest “declare `x∈ℂ`” where applicable.  
- `Unsupported(op, args)`: see §10.  
- `TimeoutExceeded` / `MaxTermsExceeded`: produced by evaluator limits.  

Diagnostic messages MUST not leak outer GLISP parser terminology; keep symbolic errors scoped and human‑readable.

---

## 12. Pattern Matching (Typed Binds & Guards)

Symbolic containers match like any struct. The § literal inside `match` is sugar for a symbolic pattern. Guards MAY reference symbolic predicates (`Polynomial[]`, `is_constant(n,x)`, domain checks).

```glisp
match e :
  § a + 0                              : a
  § 0 + a                              : a
  § u*v where Polynomial[u] && Polynomial[v] : mul_poly(u, v)
  § ∂(u^n)/∂x where is_constant(n, x)  : § n*u^(n-1)*∂u/∂x
  § sin(−x)                            : § −sin(x)
  § |x| where x>0                      : x
```

---

## 13. Interop with GLISP Contexts

- **Arena/Memory**: symbolic terms are immutable nodes; storage should use sharing/arena allocation; dedup via hash‑cons recommended.  
- **Streams**: map/filter over `⟨…⟩` terms is permitted; side‑effectful steps SHOULD preserve assumptions.  
- **Handlers**: can inject precision, numeric contexts, or backend selection on demand.  
- **Async**: long ops (solve/series/grobner) SHOULD be offloaded; timeouts route to `TimeoutExceeded` nodes rather than exceptions.

Example (assumptions + handler‑provided precision):
```glisp
with_assumptions [x>0] :
  evaluate( § sqrt(x^2), precision:128 )    // → § x
```

---

## 14. Conformance Tests (Excerpt)

**Round‑trip**
```glisp
in:  § (x + 1)² / |y| <= ∑_{i=1}^n i
out: identical AST after parse→print→parse
```

**Rewrite basics**
```glisp
§ a + 0 => a
§ a * 1 => a
§ a - a => § 0
// cautious division:
§ a/a   => (if a≠0 then § 1 else UnknownUnderAssumptions)
```

**Calc smoke**
```glisp
diff(§ x^3 + 2x^2 - x + 1, x)   == § 3x^2 + 4x - 1
integrate(§ 2x, x)              == § x^2
limit(§ sin x / x, x, 0)        == § 1
```

**Linear algebra**
```glisp
determinant(§ [[a,b],[c,d]])    == § a*d - b*c
```

**Assumptions**
```glisp
with_assumptions [x>0] : simplify(§ sqrt(x^2)) == § x
simplify(§ sqrt(x^2))  == § |x|   // without assumptions
```

---

## 15. Examples (Authoring Ergonomics)

```glisp
// ASCII authoring
§ x^2 + 3*(x+1) + sin^2(x) + A_ij*v_j

// Unicode authoring (printer default)
§ x² + 3(x+1) + sin²x + A_ij v_j

// Calculus sugar
diff( § ∫_0^x t^2 dt , x )  // → § x^2

// Vector calc sugar
§ ∇·(f,g,h)   // div
§ ∇×(f,g,h)   // curl
```

---

## 16. Compatibility Notes

- Add `⟨⟩` to `#lang.bracket` in **02_Glisp_Lang.md** as shown in §1.1.  
- No other files require changes. If printers previously emitted ASCII only, ensure `printer.ascii` toggle is exposed.

## Symbolic Collection and Sections

Symbolic `⟨…⟩` **collects only**; it does not trigger application. Section data appears as a collected datum inside `⟨⟩`.

**Examples**
```glisp
⟨∇·F + curl(F)⟩
↦ ⟨(+ (div F) (curl F))⟩

⟨f : a b⟩
↦ ⟨(f a b)⟩
```

---
*End of GLISP — Symbolic (Symbolic Computation Specification)*
