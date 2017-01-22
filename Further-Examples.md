# Further examples

This article demonstrates simple examples using the CENode library.

**In all cases, CENode has been imported into either a webpage or into a Node app.**

_Note: you can enter a Node interactive prompt by running `node` in your terminal._

## Basic

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ person ~ P')
node.concepts.person.name // -> "person"
```

## Relationships

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ house ~ H')
node.addSentence('conceptualise a ~ person ~ P that ~ lives in ~ the house H')
node.concepts.lives_in // -> [house CEConcept]
```

## Instantiation

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ person ~ P that has the value V as ~ age ~')
node.addSentence('there is a person named Jane that has 53 as age');
node.instances.jane.age // -> "53"
```

## Modification

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ person ~ P')
node.addSentence('conceptualise the person P1 ~ is married to ~ the person P2')
node.addSentence('there is a person named Jane')
node.addSentence('the person Jane is married to the person Sam')
node.instances.jane.is_married_to // -> [Sam CEInstance]
```

## Inheritance

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ house ~ H')
node.addSentence('conceptualise a ~ person ~ P that ~ lives in ~ the house H')
node.addSentence('conceptualise a ~ teacher ~ T that is a person')
node.addSentence('there is a teacher named \'Mrs Smith\' that lives in the house \'Number 23\'')
node.instances.mrs_smith.lives_in // -> [Number 23 CEInstance]
```

## Multiple inheritance

```javascript
const node = new CENode();
node.addSentence('conceptualise a ~ house ~ H')
node.addSentence('conceptualise a ~ person ~ P that ~ lives in ~ the house H')
node.addSentence('conceptualise a ~ professional ~ P that has the value V as ~ job title ~')
node.addSentence('conceptualise a ~ teacher ~ T that is a person and is a professional')
node.addSentence('there is a teacher named \'Mrs Smith\; that lives in the house \'Number 23\' and has \'English Teacher\' as job title')
node.instances.mrs_smith.lives_in // -> [Number 23 CEInstance]
node.instances.mrs_smith.job_title // -> "English Teacher"