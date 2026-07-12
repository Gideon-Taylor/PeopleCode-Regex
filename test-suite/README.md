# RE2 Test Suite (NDJSON)

A condensed, machine-readable form of the RE2 regex test cases published at
[sihlfall/regex-test-cases](https://github.com/sihlfall/regex-test-cases). Those cases were
originally collected by capturing the output of the test suite for Google's
[RE2](https://github.com/google/re2) regex engine.

This repository reformats the original data so that it can be consumed directly by a test runner:
each test case is a single line containing one self-contained JSON object (NDJSON). The
`RE2TestRunner.pcode` in the parent directory uses these files to validate the PeopleCode regex
engine against RE2's expected results.

## Contents

The `data/` directory holds 27 files totaling **5,716,884 test cases**, named `NNN_Category_Variant.ndjson`.
The category in the filename indicates what each group of cases exercises — for example literal
matching (`EgrepLiterals`), repetition with and without capture groups (`Repetition`), character
classes, line endings, and UTF-8 handling.

## Scope: unanchored, leftmost-first only

The original data records four results for every regex/input pair — the cross product of two match
semantics (RE2's default leftmost-first, and leftmost-longest via `re_longest`) and two anchoring
modes (fully anchored at both ends, and unanchored):

```
[ for each regex
    [ for each input
        [
            [ re2,        anchored at start and end ],
            [ re2,        unanchored                ],
            [ re_longest, anchored at start and end ],
            [ re_longest, unanchored                ]
        ]
    ]
]
```

**These files keep only the second entry: RE2, unanchored.** The two anchored variants and the
leftmost-longest unanchored variant were discarded. Do not use this data to validate anchored or
leftmost-longest behavior — those expectations are not present here.

## Record format

Every line is one test case:

```json
{"regex":"a","input":"ba","expected":{"match":[1,2]}}
```

| Field | Description |
| --- | --- |
| `regex` | The pattern to compile. |
| `input` | The subject string to match against. |
| `expected` | The expected result: `null` if the pattern does not match, otherwise an object. |

When `expected` is non-null it contains:

- `match` — a `[start, end]` pair giving the bounds of the overall match. `end` is exclusive.
- `groups` — present only for patterns with capture groups. An array with one entry per group,
  each either a `[start, end]` pair or `null` if the group did not participate in the match.

```json
{"regex":"(a)","input":"aa","expected":{"match":[0,1],"groups":[[0,1]]}}
{"regex":"(?:(a){0})","input":"a","expected":{"match":[0,0],"groups":[null]}}
```

Offsets are **character** offsets, not byte offsets. In the UTF-8 test files, matching `a` against
`☺aa` yields `[1, 2]` even though `☺` occupies three bytes.

## License

The `LICENSE` file is the one distributed with the original test cases, as this test data is a
transformation of that data.
