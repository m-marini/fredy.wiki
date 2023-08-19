The file describes the inferential model.

The model consists of a list of assertions whose value is a fuzzy logic expression.

Each predicate (assertions or axioms) is identified by a string.

Expressions are represented by a tree whose nodes are the basic operators of fuzzy logic.

The roots of the global tree are the hypotheses of the model, the leaves instead are the axioms while the intermediate nodes are the partial inferences.

The model is composed of an object whose properties are the assertions.

The assertion has an expression property defined by a fuzzy logic operator.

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

