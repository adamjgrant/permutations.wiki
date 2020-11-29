# Permyscript is a shorthand syntax to compile to regular ol' json. It is finely-tuned to make permutation configurations easier to write.

Despite being a script, it does not require any special extra compiler, instead it leverages the text field of a JSON array value.

~~~json
{
  "main": [
    { 
      "permyscript": `
        Foo
        Bar
          Fizz
      ` 
    }
  ]
}
~~~

Is equivalent to

~~~json
{
  "main": [
    "Foo", "Bar", [
      "Fizz"
    ]
  ]
}
~~~

## Quick branching shortcut

~~~json
{
  "main": [
    { 
      "permyscript": `
        It's nice to <<
          finally
          at last
        >> meet you
      ` 
    }
  ]
}
~~~

is equivalent to

~~~json
{
  "main": [
    "It's nice to ", { "branch": "finally-or-at-last", "then": [" meet you"] }
  ],
  "finally-or-at-last": [
    "finally", "at last"
  ]
}
~~~