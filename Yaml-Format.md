The file describes the inferential model.

The model consists of a list of assertions whose value is a fuzzy logic expression.

Each predicate (assertions or axioms) is identified by a string.

Expressions are represented by a tree whose nodes are the basic operators of fuzzy logic.

The roots of the global tree are the hypotheses of the model, the leaves instead are the axioms while the intermediate nodes are the partial inferences.

The model is composed of an object whose properties are the assertions.

The assertion has an expression property defined by a fuzzy logic tree.

fuzzy logic tree nodes have the main `type` property which determines the type of operator and characteristic properties of each operator.

## Example

Below is an example with two hypothesis: `tiger`, `cheetah`

One partial inference: `is-predatory`

Four axioms: `has-strips`, `is-speckled`, `is-mammal`, `is-carnivorous`


```yaml
tiger:
  expression:
    type: and
    expressions:
      - type: predicate
        id: is-predatory
      - type: predicate
        id: has-strips
cheetah:
  expression:
    type: and
    expressions:
      - type: predicate
        id: is-predatory
      - type: predicate
        id: is-speckled
is-predatory:
  expression:
    type: and
    expressions:
      - type: predicate
        id: is-mammal
      - type: predicate
        id: is-carnivorous

```

## Predicate Node

Attributes:

- `type`: `predicate`
- `id`: the predicate identifier

If the predicate is an axiom the value is required by the human operator.
Otherwise the value is calculated by applying the model assertion.

E.g.
```yaml
type: predicate
id: is-mammal
```

## Not Node

Attributes:

- `type`: `not`
- `expression`: the node expression

The `not` operator returns the negation of the operand `y = 1 - x`

E.g.
```yaml
type: not
expression:
  type: predicate
  id: is-mammal
```

## Very Node

Attributes:

- `type`: `very`
- `expression`: the node expression

The `very` operator is a hedges that modifies the truth value reinforcing the very true values `y = x^2`.

E.g.
```yaml
type: very
expression:
  type: predicate
  id: is-mammal
```

## Somewhat Node

Attributes:

- `type`: `somewhat`
- `expression`: the node expression

The `somewhat` operator is a hedges that modifies the truth value reinforcing the somewhat true values `y = sqrt(x)`.

E.g.
```yaml
type: somewat
expression:
  type: predicate
  id: is-mammal
```

## Very Node

Attributes:

- `type`: `very`
- `expression`: the node expression

The `very` operator is a hedges that modifies the truth value reinforcing the very true values `y = x^2`.

E.g.
```yaml
type: very
expression:
  type: predicate
  id: is-mammal
```

## And Node

Attributes:

- `type`: `and`
- `expressions`: list of expression

The operator `and` performs the operation of logical intersection of the expressions returning true when all the expressions are true.

In fuzzy logic it returns the minimum value of the expressions `y = min(x1, x2, ...)`

E.g.
```yaml
type: and
expressions:
  - type: predicate
    id: is-mammal
  - type: predicate
    id: is-carnivorous
```

## Or Node

Attributes:

- `type`: `or`
- `expressions`: list of expression

The operator `or` performs the operation of logical union of the expressions returning false when all the expressions are false.

In fuzzy logic it returns the maximum value of the expressions `y = max(x1, x2, ...)`

E.g.

```yaml
type: or
expressions:
  - type: predicate
    id: is-mammal
  - type: predicate
    id: is-carnivorous
```

## Iff Node

Attributes:

- `type`: `iff`
- `expression1`: first expression
- `expression2`: second expression

The `iff` operator performs the logical 'if and only if' operation on the two expressions then returns true only if the two expressions have the same value.

In fuzzy logic it returns `y = 1 - |a - b|`

E.g.

```yaml
type: iff
expression1:
  - type: predicate
    id: is-mammal
expression2:
  - type: predicate
    id: is-carnivorous
```

## Implies Node

Attributes:

- `type`: `implies`
- `expression1`: first expression
- `expression2`: second expression

The `implies` operator performs the logical 'implies' operation on the two expressions then returns false only if the first expressions is true and the second expression is false.

In fuzzy logic it returns `y = min(1 - a + b, 1)`

E.g.

```yaml
type: implies
expression1:
  - type: predicate
    id: is-mammal
expression2:
  - type: predicate
    id: is-carnivorous
```

## IsParadox Node

Attributes:

- `type`: `isParadox`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `isParadox` operator computes the paradox truth value between the assertion expression and negation expression then returns true when both the expression are true.

In fuzzy logic it returns `y = max(0, a + b - 1)`

E.g.

```yaml
type: isParadox
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

## IsCertain Node

Attributes:

- `type`: `isCertain`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `isCertain` operator computes the certain truth value between the assertion expression and negation expression then returns true when the assrtion is opposite the negation.

In fuzzy logic it returns `y = max(0, 1 - abs(1 - a - b))`

E.g.

```yaml
type: isCertain
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

## isTrue Node

Attributes:

- `type`: `isTrue`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `isTrue` operator computes the truth value between the assertion expression and negation expression then returns true when the assertion is true and the negationis false.

In fuzzy logic it returns `y = min(a, 1 - b)`

E.g.

```yaml
type: isTrue
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

