Beyond combining properties and widening optionality, the merge handles the
particular ways that sample-derived schemas disagree:

- **Required** — an object requires only what both sides require: a value without
  a member makes it optional, as a recorded sample requires every member it has.
  What an inline `allOf` part requires is narrowed the same way.
- **Null** — a value observed only as `null` has the type `null`. Merged with a
  real type, the result is that type, made nullable (`["string", "null"]`), rather
  than a conflict.
- **Arrays only ever seen empty** — `{"type": "array", "maxItems": 0}` says nothing
  about the items, so the other side's items are adopted, and item bounds widen to
  cover both sides.
- **Tuples** — a tuple (`prefixItems`) merges position by position with a tuple of
  its length. A sample keeps no length, so a list whose item type fits every
  position, such as `[x, y, z]` recorded as a list of numbers, merges into each
  position too. Any other list or tuple becomes an alternative beside it in a
  `oneOf`, and later samples go to the alternative of their own shape, or add one.
- **Numeric widening** — an integer in one sample and a floating-point number in
  another merge to a number.
- **Integer formats** — an integer without a format, as every sample is, keeps
  the other side's: a declared `int64` stays. Of `int32` and `int64` the wider
  stays, and an example that does not fit 32 bits makes an `int32` an `int64`
  (`uint32` and `uint64` alike).
- **Dates in two encodings** — a value seen as a date-time string in one sample and
  as a Unix timestamp integer in another becomes a `oneOf` of the two, rather than
  one silently discarding the other.
- **Dates in ISO 8601's basic form** — a string declared `date-basic`, such as
  `"20260320"`, keeps the format when a sample, which is recorded without one,
  holds such a date too, and loses it when the sample holds something else.
- **Objects or arrays** — a value seen as an object in one sample and as an
  array in another, such as a job's images, one per direction or a list of
  frames, becomes a `oneOf` of the two, and further samples go to theirs.
- **Strings keep no format only one side has** — a string without a format,
  such as an upstream specification declares or values that shared none left
  behind, stays without one when merged with a string that has one, such as a
  recorded `uuid`: one value cannot say what every value is, and a client
  generated from the claim would reject the values it does not fit. The two
  dates above are the exceptions, where both sides' values fit the format.
- **Links beyond ASCII** — a `uri` merged with an `iri`, a link that may hold
  characters beyond ASCII, as `https://freepublicapis.com/dólar-y-monedas-api`,
  becomes an `iri`: every URI is one, and a client that kept a URI would
  write such a link back escaped.
- **Empty dates and links** — a `date`, `date-time`, `uri` or `iri` keeps its
  format when a sample holds an empty string, a value left out, and takes the
  other's example over it. It does only where every value without the format
  was empty, in whatever order the samples are merged.
- **Examples that show more** — an example of a zero value, `""`, `0` or
  `false`, gives way to one of the same type that is not, so the merged
  example shows what the API sends, and is a zero value only where every
  sample held one.
- **Numbers sent as strings** — a value seen as a numeric string, such as
  `"9.5"`, in one sample and as a number, such as `0.0`, in another becomes a
  `oneOf` of a string and a number; an integer's alternative is a number, as the
  strings may hold fractions. A `0.0` beside a string that holds words, such as
  `"foo"`, says no more than null, and the string stays.
- **Numbers or words** — a value seen as a number in one response body and as
  words in another, as a plan's traffic, `30` or `"unlimited"`, becomes a
  `oneOf` of the two, the number first, and further samples go to theirs. A
  parameter's value is no such sample: words sent to a parameter declared an
  integer, such as `abc`, fail the merge.
- **Dates with and without a time** — a value seen as a `date` in one sample and
  as a `date-time` in another, as Notion's date `start` is, becomes a `oneOf` of
  the two.
- **Union routing** — when one side already covers several shapes, with `oneOf`
  or `anyOf`, the other is merged into whichever branch it matches. Of a tagged
  union's objects, the branch is the one whose pinned properties — a `const` or
  one-value `enum`, such as `"type": {"const": "select"}` — the sample has, so a
  sample never lands in a sibling's branch; of several that match, it is the one
  that declares the most of the sample's properties, so a full object wins over
  its partial form. Of branches that pin nothing, it is likewise the one that
  declares the most of the sample's properties, and, of those that declare as
  many, one whose required properties the sample has. With none that matches, the merge
  fails and names the values it got. A branch that is itself a union matches as
  its own branches do, an integer matches a number branch, and a string without
  a format matches when no branch has the sample's.
- **Samples** — a union marked `x-samples` (see `Samples`) holds samples of one
  value, such as the elements of a recorded array, not alternatives the value may
  take. Merged into a union, each sample goes into the branch it matches, so the
  elements of a list of mixed variants each reach their own; merged into a schema
  that is no union, each is merged into it in turn; merged into another union of
  samples, they join it, for the caller to collapse. Unlike `examples`, which
  hold values and stay in the specification, it holds schemas inferred from
  values and is only a working marker between the inference and the merge:
  openapi-enrich routes or collapses every one, so none reaches a finished
  specification.
- **Common properties beside a union** — an `allOf` of objects and one union
  takes each sampled property into the part that declares it, and the rest into
  the branch the whole sample matches.
- **Scalar-or-array parameters** — a parameter that appeared as a bare value in one
  sample and as an array in another merges the value into the array's item schema.
- **Enums** — an example value not yet present in an enum is added to it.
- **Extensions** — a parameter, response or media type keeps its own extensions,
  such as an `x-go-name` added by hand, and gains those only the other side has.
  An extension both sides have must have the same value on both.
