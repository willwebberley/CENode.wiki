# Transforms

Transforms were introduced in CENode 3.0.8.

Transforms are a feature of CENode that allow instances to change their own properties based on certain conditions. They are similar to Rules, but are slightly more complex and flexible.

## Overview

At the core of a transform is the _transform function_, which is a short JavaScript snippet that is evaluated in order to update a particular instance. Individual instances can use an instance of `transform` in order to implement it. Usually, a specific transform instance is specific to another type of instance, though this doesn't have to be the case.

A single instance can use multiple transforms, which are executed "in order", allowing you to chain transforms. This is useful if the input to a particular function is dependent on the output of another.

Transforms are useful if you sometimes find you are writing lots of repetitive CE or if rules aren't suitable for your particular use case.

## Using the `transform` and `transformer` concepts

The `transform` and `transformer` concepts (in the `core` CENode model) make it easy to use transforms in your own implementations.

In this example, we will have a `person` concept which has two values we explicitly define: `first name` and `last name`. We can use a transform to automatically generate a `full name` when one of the first or last name is updated.

First, we declare the `person` concept and specify that it is a `transformer` (allowing it to `use` transforms without needing to explicitly declare it):

```
conceptualise a ~ person ~ P that is a transformer and has the value V as ~ first name ~ and has the value W as ~ last name ~ and has the value X as ~ full name ~
```

Instead of extending `transformer`, we could directly add `... and ~ uses ~ the transform T ...` to the `person concept`. It is up to you.

Now we can create the `transform` that instances of `person` can use:

```
there is a transform named t1 that has 'full name' as output and has 'this.first_name + " " + this.last_name' as transform function
```

And finally we can instantiate a new person to see the effect:

```
there is a person named p1 that has Jane as first name and has Smith as last name and uses the transform t1
```

Now, if we inspect the `p1` instance, we can verify the transform worked:

```javascript
node.instances.p1.full_name
// "Jane Smith"
```

## Using a `transform policy`

Directly extending the `transformer` concept is useful in one-off situations, but can be a pain if you want to create lots of instances of the same type that all use the same transform - since it'd involve attaching the transform individually to each instance you create.

An alternative is to use a _transform policy_, which leverages CENode's agent to add the appropriate transforms on your behalf, meaning that you only need to declare the use of a transform at the concept level, rather than on individual instances.

In this example, we will use a transform to generate a human-readable date property on instances of `timestamp`. In the core CENode model, the `timestamp` concept already inherits from `transformer`, and so there isn't much more work for us to do.

Firstly, we need to make sure that there is an agent active on our node instance so that it is able to observe and act on the policy:

```javascript
node.attachAgent();
```

