# ALGO — Pseudocode Language Spec

A minimal, readable pseudocode language for communicating algorithms.

## Values

```
numbers     42, 3.14
booleans    true, false
strings     "hello"
lists       [1, 2, 3]
maps        {key: value, key2: value2}
null        ∅
```

## Variables

```
x ← 5              # assignment
x ← y ← 0          # chain assignment
```

## Operators

```
+ - × / mod        # arithmetic
= ≠ < > ≤ ≥        # comparison
∧ ∨ ¬              # and, or, not
∈ ∉                # in, not in
∪ ∩                # union, intersection
```

## Control Flow

```
if condition:
  body

if condition:
  body
else:
  body

while condition:
  body

for x in collection:
  body

for i ← 1 to n:
  body
```

## Functions

```
FUNCTION_NAME(param1, param2) → return_type
─────────────────────────────────────────────
  body
  return value
```

## Data Structures

```
STRUCT Name
  field1: type
  field2: type
```

## Comments

```
# single line comment
```

## Built-ins

```
len(x)             # length
max(a, b)          # maximum
min(a, b)          # minimum
abs(x)             # absolute value
floor(x)           # round down
print(x)           # output
```
