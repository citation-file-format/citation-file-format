# Developer notes

## Testing

The directories `tests/examples-failing` and `tests/examples-passing` contain a collection of `CITATION.cff` files used for
testing. As their names suggest, `tests/examples-failing` contains examples of `CITATION.cff` files that should not pass
validation, whereas `tests/examples-passing` contains files that should. In addition to these, we also extract CFF snippets from
`schema-guide.md` and check that they are valid.

Testing can be done using [`uv`](https://docs.astral.sh/uv/) and `pytest`. First, install the required dependencies used in testing:

```shell
uv sync
```

Then run the tests with:

```shell
uv run pytest tests/ -v
```

During the test, `CITATION.cff` files are validated against the schema from `schema.json` using `jsonschema`. You should expect
to see output similar to this:

```
tests/test_cff_files.py::test[pass:reference-conference-paper] PASSED     [  0%]
tests/test_cff_files.py::test[pass:entity-author-with-affiliation] PASSED [  0%]
tests/test_cff_files.py::test[pass:software-without-a-doi] PASSED         [  0%]
tests/test_cff_files.py::test[pass:bso-toolbox] PASSED                    [  1%]
tests/test_cff_files.py::test[pass:pcmid8] PASSED                         [  1%]

... some output omitted...

tests/test_cff_files.py::test[fail:orcid-trailing-chars] PASSED           [ 10%]
tests/test_cff_files.py::test[fail:orcid-trailing-spaces] PASSED          [ 10%]
tests/test_cff_files.py::test[fail:additional-key] PASSED                 [ 11%]
```

Followed by the output from testing the snippets:

```
tests/test_snippets_from_schema_guide.py::test[L25-L30] PASSED            [ 11%]
tests/test_snippets_from_schema_guide.py::test[L38-L59] PASSED            [ 11%]
tests/test_snippets_from_schema_guide.py::test[L73-L90] PASSED            [ 11%]
tests/test_snippets_from_schema_guide.py::test[L102-L113] PASSED          [ 12%]
tests/test_snippets_from_schema_guide.py::test[L153-L153] PASSED          [ 12%]

... some output omitted ...

tests/test_snippets_from_schema_guide.py::test[L4106-L4108] PASSED        [ 99%]
tests/test_snippets_from_schema_guide.py::test[L4118-L4118] PASSED        [ 99%]
tests/test_snippets_from_schema_guide.py::test[L4121-L4121] PASSED        [ 99%]
tests/test_snippets_from_schema_guide.py::test[L4124-L4124] PASSED        [100%]
```

## Publishing

The following is a non-exhaustive todo list when preparing a new release of the Citation File Format.

1. Verify that all contributors who want to be acknowledged have been included as `contributors` in `CITATION.cff`
2. Verify that the version strings are updated throughout the code base. Be careful with batch-changing the version string
   (e.g. with `sed`), because maybe not all version strings should be bumped, it may depend on context.
3. Verify that the tests pass on a fresh download & venv & install & pytest
4. Manually trigger the link checker
5. Manually trigger other workflows if relevant

## Schema documentation

### Documentation of properties and usage recommendations

Semantic descriptions of *properties* and usage recommendations are documented in the schema itself, in the `description` of the respective `properties` item.
`#/**/properties/<property>/description` should document the property in relation to its parent object or the root object to make the documentation context-specific.
Usually, a definite article and reference to the respective ancestor object ("The ... of the ...") will be used.

Semantic descriptions of *definitions* are documented in the definition's `description`.
`#/$defs/<definition>/description` should document the defined type generically to keep the definition re-usable and its documentation independent of its actual usage.
Usually, an indefinite article ("A ...") will be used.

E.g.,:

- `#/properties/foo/description`: `The 'foo' of the software or dataset.`  (if `foo` is a required property, or not specifically recommended)
- `#/$defs/foo/description`: `A 'foo'.`
- `#/$defs/foo/properties/bar/description`: `The 'bar' of the 'foo'. Recommended.` (if `bar` is a recommended property of `foo`)
- `#/$defs/bar/description`: `A 'bar'`
- `#/$defs/foo/properties/baz/description`: `The 'baz' of the 'foo'.`
- `#/$defs/baz/description`: `A 'baz'`

The following key phrases are used:

- `Recommended.`: should be provided whenever available
- `Recommended; preferred over <property>.`: recommended with a relative preference.
- `Recommended if <property> unavailable.`: conditional recommendation.

*Requiredness* is only documented by inclusion in `required` in the schema itself.
