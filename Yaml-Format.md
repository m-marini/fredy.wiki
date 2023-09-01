The file describes the inferential model and predicate i18n translations.

```yaml
---
version: "0.1"
model:
  assertions:
    ...
languages:
  default:
    ...
  it:
    ...
  fr:
    ...
```

The model consists of a list of assertions whose value is a fuzzy logic expression.

Each predicate (assertions or axioms) is identified by a string.

Expressions are represented by a tree whose nodes are the basic operators of fuzzy logic.

The roots of the global tree are the hypotheses of the model, the leaves instead are the axioms while the intermediate nodes are the partial inferences.

The model is composed of an object whose properties are the assertions.

The assertion has an expression property defined by a fuzzy logic tree.

Fuzzy logic tree nodes have the main `type` property which determines the type of operator and characteristic properties of each operator.

## Example

Below is an example with two hypothesis: `tiger`, `cheetah`

One partial inference: `is-predatory`

Four axioms: `has-strips`, `is-speckled`, `is-mammal`, `is-carnivorous`


```yaml
model:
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
language:
  default:
    is-carnivorous: "The animal is carnivorous"
    is-mamal: "The animal is a mamal"
    is-carnivorous: "The animal is carnivorous"
    is-predatory: "The animal is predatory"
    is-speckled: "The animal is speckled"
    is-speckled: "The animal is speckled"
    has-strips: "The animal has strips"
    cheetah: "The animal is a cheetah"
    tiger: "The animal is a tiger"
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

## isCertain Node

Attributes:

- `type`: `isCertain`
- `expression`: the node expression

The `isCertain` operator is a hedges that modifies the truth value reinforcing false and true `y = |1 - a * 2)|`.

E.g.
```yaml
type: isCertain
expression:
  type: predicate
  id: is-mammal
```

## isCertainTrue Node

Attributes:

- `type`: `isCertainTrue`
- `expression`: the node expression

The `isCertainTrue` operator is a hedges that modifies the truth value reinforcing true `y = max(0, a * 2 - 1)`.

E.g.
```yaml
type: isCertainTrue
expression:
  type: predicate
  id: is-mammal
```

## isCertainFalse Node

Attributes:

- `type`: `isCertainFalse`
- `expression`: the node expression

The `isCertainFalse` operator is a hedges that modifies the truth value reinforcing false `y = max(0, 1 - a * 2)`.

E.g.
```yaml
type: isCertainFalse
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

## Xor Node

Attributes:

- `type`: `xor`
- `expressions`: list of expression

The operator `xor` performs the operation of logical exclusive disjunction of the expressions returning false when all the expressions are false.

In fuzzy logic it returns the maximum value of the single expression truth `y = max(min(x1, 1-x2, ..., 1-xn), min(1-x1, x2, ..., 1-xn), ..., min(1-x1, 1-x2, ..., xn))`

E.g.

```yaml
type: xor
expressions:
  - type: predicate
    id: is-mammal
  - type: predicate
    id: is-carnivorous
```

## Iff Node

Attributes:

- `type`: `iff`
- `antecedent`: antecedent expression
- `consequent`: consequent expression

The `iff` operator performs the logical 'if and only if' operation on the two expressions then returns true only if the two expressions have the same value.

In fuzzy logic it returns `y = max(min(x, y), min(1-x, 1-y))`

E.g.

```yaml
type: iff
antecedent:
  - type: predicate
    id: is-mammal
consequent:
  - type: predicate
    id: is-carnivorous
```

## Implies Node

Attributes:

- `type`: `implies`
- `antecedent`: antecedent expression
- `consequent`: consequent expression

The `implies` operator performs the logical 'implies' operation on the two expressions then returns false only if the first expressions is true and the second expression is false.

In fuzzy logic it returns `y = max(1-a, b)`

E.g.

```yaml
type: implies
antecedent:
  - type: predicate
    id: is-mammal
consequent:
  - type: predicate
    id: is-carnivorous
```

## IsAntinomy Node

Attributes:

- `type`: `isAntinomy`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `isAntinomy` operator computes the antinomy truth value between the assertion expression and negation expression then returns true when both the expression are true.

In fuzzy logic it returns `y = max(0, a + b - 1)`

E.g.

```yaml
type: isAntinomy
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-bird
```

## Certainty Node

Attributes:

- `type`: `certainty`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `certainty` operator computes the certainty truth value between the assertion expression and negation expression then returns true when the assertion is opposite the negation.

In fuzzy logic it returns `y = max(min(assertion, 1 - negation), min(1 - assertion, negation))`

E.g.

```yaml
type: certainty
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

## Truth Node

Attributes:

- `type`: `truth`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `truth` operator computes the truth value between the assertion expression and negation expression then returns true when the assertion is true and the negation is false.

In fuzzy logic it returns `y = min(a, 1 - b)`

E.g.

```yaml
type: truth
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

## Falsity Node

Attributes:

- `type`: `falsity`
- `assertion`: the assertion expression
- `negation`: the negation expression

The `truth` operator computes the truth value between the assertion expression and negation expression then returns true when the assertion is false and the negation is true.

In fuzzy logic it returns `y = min(1 - a, b)`

E.g.

```yaml
type: falsity
assertion:
  - type: predicate
    id: is-mammal
negation:
  - type: predicate
    id: is-carnivorous
```

