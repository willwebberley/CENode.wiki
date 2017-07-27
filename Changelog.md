# CENode changelog

Each version recorded below matches an NPM installation candidate.

## 3.0.12

* Addition of a `gist policy` to the `core` model
* Addition of a `gist policy` handler, which forwards gist cards to the specified target agent
* For more information, see [`gist policy`](https://github.com/flyingsparx/CENode/wiki/Policies#gist-policy)

## 3.0.11

* Improved robustness of the CEServer to improve reliability of instances running on CENode Explorer
* Exception-handling at the direct CE/Question/NL parser levels
* CE/Question/NL parsers now return objects explaining what happened and includes responses and the intended card type of responses. This is a more robust approach than returning ordered arrays of information

## 3.0.10

* CEServer GET `/instance` endpoint now includes instance `gist`

## 3.0.9

* CEServer GET `/instance` endpoint updated to also accept a `name` query parameter as well as `id` (though only one can be used at a time)

## 3.0.8

* Enable internal lookups of instances by concept type to also return instances that match any ancestor or descendant concept