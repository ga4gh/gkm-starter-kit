# GKM Toolkit bundles

Start with [public exports](__init__.py) and trace the relevant call in
[loading.py](loading.py). Search for the exception class in [errors.py](errors.py)
and its raise sites to locate the failing step.

## Loading and validation

1. `load_bundle` reads a JSON file, stream or name registered in `registry.py`.
   An explicit schema takes precedence over a registered schema.
   `load_repository_bundle` fetches both documents through `repository.py`.
2. `schema_validation.py` prepares the Draft 2020-12 producer schema.
   `compatibility.py` checks product versions before content validation.
3. `pointers.py` checks local JSON Pointers and expands them. Pointer errors
   are collected in `BundleReferenceError`. Schema validation runs against
   the expanded document.
4. `schema_resolution.py` finds the schema at a record's path.
   `model_conversion.py` uses schema references to distinguish models that
   share a `type`, such as VA-Spec statements. Model validation stops at the
   first failure. Preserve unrecognized producer fields.

## Compact and expanded records

In [containers.py](containers.py), compare `collection.serialized(key)` with
`collection[key]`. The former preserves local pointers and the latter can
return a typed model with links already resolved. Pass a serialized pointer
to `Bundle.resolve`. Check both default and `deep=True` exports when changing
traversal. `Bundle.normalize` expands bundle references and leaves cycles as
pointers. VRS allele normalization is a separate operation.

## Regression tests

[Bundle fixtures](../../../../tests/bundles/conftest.py) register CIViC examples
and wrap `bundles.load_bundle` with a permissive schema when none is supplied.
Pass the actual producer schema to test its constraints. To test missing or
registered schemas, call the original loader returned by the
`provide_schema_for_bundle_tests` fixture. Cover valid and invalid inputs in
`tests/bundles/unit/` and end-to-end behavior in `tests/bundles/integration/`.
