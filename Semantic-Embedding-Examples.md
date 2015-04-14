Some simple examples of embedded semantic tree. Note that for readability the attributes have been abbreviated.

A list of issues:
* Currently I am rebuilding the MathML tree, by cloning the original node. Is that what we want?
* What do we do with empty element or empty mrows. For illustration see below on Implicit multiplication.
* Usually the MathML does not change significantly. There are exceptions, though. Mmultiscripts for example.


## Single Operation

Original MathML:
```html
<math>
  <mi>a</mi>
  <mo>+</mo>
  <mi>b</mi>
  <mo>+</mo>
  <mi>c</mi>
</math>

```

Semantic Tree:
```html
<stree>
  <infixop role="addition" id="5">
    +
    <content>
      <operator role="addition" id="1">+</operator>
      <operator role="addition" id="3">+</operator>
    </content>
    <children>
      <identifier role="latinletter" font="italic" id="0">a</identifier>
      <identifier role="latinletter" font="italic" id="2">b</identifier>
      <identifier role="latinletter" font="italic" id="4">c</identifier>
    </children>
  </infixop>
</stree>

```

Semantically enriched MathML:
```html
<math>
  <mrow semantic-type="infixop" semantic-role="addition" id="5" semantic-content="1,3" semantic-children="0,2,4">
    <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="5">a</mi>
    <mo semantic-type="operator" semantic-role="addition" id="1" semantic-operator="infixop,+" semantic-parent="5">+</mo>
    <mi semantic-type="identifier" semantic-role="latinletter" id="2" semantic-parent="5">b</mi>
    <mo semantic-type="operator" semantic-role="addition" id="3" semantic-operator="infixop,+" semantic-parent="5">+</mo>
    <mi semantic-type="identifier" semantic-role="latinletter" id="4" semantic-parent="5">c</mi>
  </mrow>
</math>
```

## Operation and Relation

Original MathML:
```html
<math>
  <mn>5</mn>
  <mo>=</mo>
  <mn>3</mn>
  <mo>+</mo>
  <mn>2</mn>
</math>
```

Semantically enriched MathML:
```html
<math>
  <mrow semantic-type="relseq" semantic-role="equality" id="6" semantic-content="1" semantic-children="0,5">
    <mn semantic-type="number" semantic-role="integer" id="0" semantic-parent="6">5</mn>
    <mo semantic-type="relation" semantic-role="equality" id="1" semantic-operator="relseq,=" semantic-parent="6">=</mo>
    <mrow semantic-type="infixop" semantic-role="addition" id="5" semantic-content="3" semantic-children="2,4" semantic-parent="6">
      <mn semantic-type="number" semantic-role="integer" id="2" semantic-parent="5">3</mn>
      <mo semantic-type="operator" semantic-role="addition" id="3" semantic-operator="infixop,+" semantic-parent="5">+</mo>
      <mn semantic-type="number" semantic-role="integer" id="4" semantic-parent="5">2</mn>
    </mrow>
  </mrow>
</math>
```

Observe that for the semantic interpretation the original MathML tags are pretty irrelevant. E.g., writing numbers as identifiers still yields the same semantic markup.

Original MathML:
```html
<math>
  <mi>5</mi>
  <mo>=</mo>
  <mi>3</mi>
  <mo>+</mo>
  <mi>2</mi>
</math>
```

Enriched MathML:
```html
<math>
  <mrow semantic-type="relseq" semantic-role="equality" id="6" semantic-content="1" semantic-children="0,5">
    <mi semantic-type="number" semantic-role="integer" id="0" semantic-parent="6">5</mi>
    <mo semantic-type="relation" semantic-role="equality" id="1" semantic-operator="relseq,=" semantic-parent="6">=</mo>
    <mrow semantic-type="infixop" semantic-role="addition" id="5" semantic-content="3" semantic-children="2,4" semantic-parent="6">
      <mi semantic-type="number" semantic-role="integer" id="2" semantic-parent="5">3</mi>
      <mo semantic-type="operator" semantic-role="addition" id="3" semantic-operator="infixop,+" semantic-parent="5">+</mo>
      <mi semantic-type="number" semantic-role="integer" id="4" semantic-parent="5">2</mi>
    </mrow>
  </mrow>
</math>
```

## Multiple Operations

Original MathML:
```html
<math>
  <mi>a</mi>
  <mo>+</mo>
  <mi>b</mi>
  <mo>-</mo>
  <mi>c</mi>
  <mo>+</mo>
  <mi>d</mi>
</math>

```

Semantically enriched MathML:
```html
<math>
  <mrow semantic-type="infixop" semantic-role="addition" id="9" semantic-content="5" semantic-children="8,6">
    <mrow semantic-type="infixop" semantic-role="subtraction" id="8" semantic-content="3" semantic-children="7,4" semantic-parent="9">
      <mrow semantic-type="infixop" semantic-role="addition" id="7" semantic-content="1" semantic-children="0,2" semantic-parent="8">
        <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="7">a</mi>
        <mo semantic-type="operator" semantic-role="addition" id="1" semantic-operator="infixop,+" semantic-parent="7">+</mo>
        <mi semantic-type="identifier" semantic-role="latinletter" id="2" semantic-parent="7">b</mi>
      </mrow>
      <mo semantic-type="operator" semantic-role="subtraction" id="3" semantic-operator="infixop,-" semantic-parent="8">-</mo>
      <mi semantic-type="identifier" semantic-role="latinletter" id="4" semantic-parent="8">c</mi>
    </mrow>
    <mo semantic-type="operator" semantic-role="addition" id="5" semantic-operator="infixop,+" semantic-parent="9">+</mo>
    <mi semantic-type="identifier" semantic-role="latinletter" id="6" semantic-parent="9">d</mi>
  </mrow>
</math>
```


Original MathML:
```html
<math>
  <mi>a</mi>
  <mo>+</mo>
  <mi>b</mi>
  <mo>∘</mo>
  <mi>c</mi>
  <mi>d</mi>
  <mo>+</mo>
  <mi>e</mi>
  <mo>∘</mo>
  <mi>f</mi>
</math>

```


Semantically enriched MathML:
```html
<math>
  <mrow semantic-type="infixop" semantic-role="addition" id="10" semantic-content="1,6" semantic-children="0,13,14">
    <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="10">a</mi>
    <mo semantic-type="operator" semantic-role="addition" id="1" semantic-operator="infixop,+" semantic-parent="10">+</mo>
    <mrow semantic-type="infixop" semantic-role="multiplication" id="13" semantic-content="3" semantic-children="2,12" semantic-parent="10">
      <mi semantic-type="identifier" semantic-role="latinletter" id="2" semantic-parent="13">b</mi>
      <mo semantic-type="operator" semantic-role="multiplication" id="3" semantic-operator="infixop,∘" semantic-parent="13">∘</mo>
      <mrow semantic-type="infixop" semantic-role="implicit" id="12" semantic-content="11" semantic-children="4,5" semantic-parent="13">
        <mi semantic-type="identifier" semantic-role="latinletter" id="4" semantic-parent="12">c</mi>
        <mrow semantic-type="operator" semantic-role="multiplication" id="11" semantic-children="" semantic-operator="infixop,⁢" semantic-parent="12"/>
        <mi semantic-type="identifier" semantic-role="latinletter" id="5" semantic-parent="12">d</mi>
      </mrow>
    </mrow>
    <mo semantic-type="operator" semantic-role="addition" id="6" semantic-operator="infixop,+" semantic-parent="10">+</mo>
    <mrow semantic-type="infixop" semantic-role="multiplication" id="14" semantic-content="8" semantic-children="7,9" semantic-parent="10">
      <mi semantic-type="identifier" semantic-role="latinletter" id="7" semantic-parent="14">e</mi>
      <mo semantic-type="operator" semantic-role="multiplication" id="8" semantic-operator="infixop,∘" semantic-parent="14">∘</mo>
      <mi semantic-type="identifier" semantic-role="latinletter" id="9" semantic-parent="14">f</mi>
    </mrow>
  </mrow>
</math>
```

The latter contains an implicit operation, resulting in an empty mrow. The question is: What should we do with elements that are introduced by the semantic interpretation but not part of the original MathML. All these are invisible characters: invisible times, invisible comma, function application.

## Implicit multiplication

To illustrate the point clearer:

Original MathML:
```html
<math>
  <mi>a</mi>
  <mi>b</mi>
</math>

```

Semantic Tree:
```html
<stree>
  <infixop role="implicit" id="3">
    ⁢
    <content>
      <operator role="multiplication" id="2">⁢</operator>
    </content>
    <children>
      <identifier role="latinletter" font="italic" id="0">a</identifier>
      <identifier role="latinletter" font="italic" id="1">b</identifier>
    </children>
  </infixop>
</stree>

```

Semantically enriched MathML:
```html
<math>
  <mrow semantic-type="infixop" semantic-role="implicit" id="3" semantic-content="2" semantic-children="0,1">
    <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="3">a</mi>
    <mrow semantic-type="operator" semantic-role="multiplication" id="2" semantic-children="" semantic-operator="infixop,⁢" semantic-parent="3"/>
    <mi semantic-type="identifier" semantic-role="latinletter" id="1" semantic-parent="3">b</mi>
  </mrow>
</math>

```

While in the semantic tree a new content operator is introduced, there is no equivalent MathML element. Do empty mrows really matter? This is the rendering:

Original MathML:
<math>
  <mi>a</mi>
  <mi>b</mi>
</math>

Semantically enriched MathML:
<math>
  <mrow semantic-type="infixop" semantic-role="implicit" id="3" semantic-content="2" semantic-children="0,1">
    <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="3">a</mi>
    <mrow semantic-type="operator" semantic-role="multiplication" id="2" semantic-children="" semantic-operator="infixop,⁢" semantic-parent="3"/>
    <mi semantic-type="identifier" semantic-role="latinletter" id="1" semantic-parent="3">b</mi>
  </mrow>
</math>


The more complex example from above.

Original MathML:
<math>
  <mi>a</mi>
  <mo>+</mo>
  <mi>b</mi>
  <mo>∘</mo>
  <mi>c</mi>
  <mi>d</mi>
  <mo>+</mo>
  <mi>e</mi>
  <mo>∘</mo>
  <mi>f</mi>
</math>


Semantically enriched MathML:
<math>
  <mrow semantic-type="infixop" semantic-role="addition" id="10" semantic-content="1,6" semantic-children="0,13,14">
    <mi semantic-type="identifier" semantic-role="latinletter" id="0" semantic-parent="10">a</mi>
    <mo semantic-type="operator" semantic-role="addition" id="1" semantic-operator="infixop,+" semantic-parent="10">+</mo>
    <mrow semantic-type="infixop" semantic-role="multiplication" id="13" semantic-content="3" semantic-children="2,12" semantic-parent="10">
      <mi semantic-type="identifier" semantic-role="latinletter" id="2" semantic-parent="13">b</mi>
      <mo semantic-type="operator" semantic-role="multiplication" id="3" semantic-operator="infixop,∘" semantic-parent="13">∘</mo>
      <mrow semantic-type="infixop" semantic-role="implicit" id="12" semantic-content="11" semantic-children="4,5" semantic-parent="13">
        <mi semantic-type="identifier" semantic-role="latinletter" id="4" semantic-parent="12">c</mi>
        <mrow semantic-type="operator" semantic-role="multiplication" id="11" semantic-children="" semantic-operator="infixop,⁢" semantic-parent="12"/>
        <mi semantic-type="identifier" semantic-role="latinletter" id="5" semantic-parent="12">d</mi>
      </mrow>
    </mrow>
    <mo semantic-type="operator" semantic-role="addition" id="6" semantic-operator="infixop,+" semantic-parent="10">+</mo>
    <mrow semantic-type="infixop" semantic-role="multiplication" id="14" semantic-content="8" semantic-children="7,9" semantic-parent="10">
      <mi semantic-type="identifier" semantic-role="latinletter" id="7" semantic-parent="14">e</mi>
      <mo semantic-type="operator" semantic-role="multiplication" id="8" semantic-operator="infixop,∘" semantic-parent="14">∘</mo>
      <mi semantic-type="identifier" semantic-role="latinletter" id="9" semantic-parent="14">f</mi>
    </mrow>
  </mrow>
</math>