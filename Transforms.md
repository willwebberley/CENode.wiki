# Transforms

Transforms were introduced in CENode 3.0.8.

Transforms are a feature of CENode that allow instances to change their own properties based on certain conditions. They are similar to Rules, but are slightly more complex and flexible.

At the core of a transform is the _transform function_, which is a short JavaScript snippet that is evaluated in order to update a particular instance.

## Basic usage and example

Using both the `transform` and `transformer` concepts (in the `core` CENode model) is an easy way to use transforms. 

In this example, we have a `person` concept which has two values we explicitly define: `first name` and `last name`. We can use a transform to automatically generate a `full name` when one of the first or last name is updated.

First, we declare the `person` concept and specify that it is a `transformer` (allowing it to `use` transforms without needing to explicitly declare it).

```
conceptualise a ~ person ~ P that is a transformer and has the value V as ~ first name ~ and has the value W as ~ last name ~ and has the value X as ~ full name ~
```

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