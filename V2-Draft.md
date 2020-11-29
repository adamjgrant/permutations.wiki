# New Features for a v2 draft of permutations

## Allow empty strings

~~~json
{
  "main": [
    "Good morning! ", "", [
      "How are you?"
    ]
  ]
}
~~~

~~~
Good morning! How are you?
How are you?
~~~

## Rotate

Rotate automatically calculates all the unordered permutations of a one-level array and translates this into a new array.

So this...

~~~json
{
  "main": [
    { "rotate": [ "foo", "bar" ] }, [
      "fizz", "buzz"
    ]
  ]
}
~~~

...is the equivalent of

~~~json
{
  "main": [
    "foobar", "barfoo", [
      "fizz", "buzz"
    ]
  ]
}
~~~

~~~json
{
  "main": [
    "Example DNA Sequence ", [
      { "rotate": ["A", "T"] }, [
        { "rotate": ["G", "C"] }
      ]
    ]
  ]
}
~~~

~~~
ATGC
TAGC
TACG
ATCG
~~~

Specify a custom join string, such as a space.

~~~json
{
  "main": [
    "All personnel ", {
      "rotate": ["must have a parents signature", "ages 18 and younger"], "join": " "
    }
  ]
}
~~~

~~~
All personnel ages 18 and younger must have a parents signature
All personnel must have a parents signature ages 18 and younger
~~~

## One random is its own method

Instead of `new Tree(data, true)` where the second parameter is "one_random" the one_random selection is based on a call, not the instantiation.

~~~javascript
const tree = new Tree(data);
tree.permutations; // Return all permutations
tree.one_random;   // Return one random permutation
~~~