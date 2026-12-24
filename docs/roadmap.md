# Roadmap

## Where merging still narrows

Merging should only ever widen, but in these cases the merged schema rejects
a value one of the sides allowed:

- **An integer merged with a string of words** stays an integer, without a
  word of the string. The other way round, it is an error. Either a `oneOf`
  of the two or an error would do in both.
- **Constraints of the specification so far** stay as they are when a sample
  does not fit them: `const`, `pattern`, `minimum`, `maximum`, their exclusive
  forms, `multipleOf`, `minLength`, `maxLength`, `uniqueItems` and
  `maxProperties`.
- **An enum** takes the example of the other side, but not its own enum or
  `const`.
- **A map** whose values have a schema keeps it when the other side allows any
  value with `additionalProperties: true`.

## Not merged yet

- Parameters described by `content`.
- The headers and links of a response, and the `examples` of a parameter or a
  media type: those of the second side are dropped.
- An `allOf` whose parts are not all objects, or with more than one union.
- The example of a parameter that becomes a list, which is dropped even where
  it is one already.
