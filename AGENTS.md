# AGENTS.md

## Project overview

The [Genomic Knowledge Model (GKM)](docs/about.md) is part of the GA4GH
Genomic Knowledge Standards (GKS) Work Stream. The Starter Kit introduces
GKM through real data, hands-on tools and stories from projects using the
standards individually and together. This repository publishes the
documentation site and the `ga4gh.gkm` Python package.

Write for readers who may be unfamiliar with GKM. Explain concepts in plain
language and use practical examples to illustrate how the standards work
together.

## GKM standards and tools

| [Standard](docs/about.md#standards) | What it represents | [Python implementation](docs/tools/reference-implementations.md) |
| --- | --- | --- |
| [GKM-Core](https://github.com/ga4gh/gkm-core) | Shared concepts such as identifiers, mappings and documents | `ga4gh.core` in vrs-python |
| [VRS](https://vrs.ga4gh.org/) | Precise molecular variation, such as an allele at a sequence location | `ga4gh.vrs` in vrs-python |
| [Cat-VRS](https://cat-vrs.ga4gh.org/) | Categories of variants defined by shared properties | `ga4gh.cat_vrs` in cat-vrs-python |
| [VA-Spec](https://va-ga4gh.readthedocs.io/) | Statements about variation, their supporting evidence and provenance | `ga4gh.va_spec` in va-spec-python |

GKM standards are language-independent. The [Python tools](docs/tools/index.md)
are optional. Distinguish their behavior from requirements in the standards.
The reference implementations construct and validate individual records.
The [GKM Toolkit](docs/tools/gkm-toolkit/index.md) loads and validates bundles,
follows links between records and exports selected data.

## Setup

Use Python 3.11 or later. From the repository root, run these commands for
a fresh checkout (see the [development guide](docs/tools/gkm-toolkit/development.md)).

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev,tests,docs,notebooks]' --pre
prek install
```

The GKM Toolkit uses prerelease versions of the Python reference
implementations. See [pyproject.toml](pyproject.toml) for dependency ranges.

## Repository layout

| Pillar | Source files | Related examples |
| --- | --- | --- |
| Data | [Sharing formats](docs/data/index.md) and [bundle guidance](docs/data/bundle/) | [ClinVar](docs/data/bundle/clinvar/) and [CIViC](notebooks/civic/bundles/) |
| Tools | [GKM Toolkit](src/ga4gh/gkm/bundles/) and [tool documentation](docs/tools/) | [Loading public bundles](notebooks/repository/) and [validation](notebooks/validation/) |
| User stories | [Vignettes](docs/user-stories/) and [patterns](docs/user-stories/patterns.yml) | [CIViC oncogenicity notebook](notebooks/civic/vignettes/oncogenicity/) |

Edit sources in `docs/`, `notebooks/` and [zensical.toml](zensical.toml).
Follow [build_docs.py](scripts/build_docs.py) to the generator for a missing
page, example or download. It recreates `docs-build/` before Zensical
writes `site/`. The downloads table queries the public bundle repository.

## Specification sources

Start with [bundle schemas and contents](docs/data/bundle/schemas-and-contents.md).
The producer schema defines collections and metadata. Its versioned W3ID
`$ref` values identify the GKM schemas for individual records. Check
[compatibility.py](src/ga4gh/gkm/bundles/compatibility.py) for supported
specification versions. These differ from Python package versions.

When results disagree, trace the discrepancy to the specification, reference
implementation, producer data or Toolkit before deciding where to fix it.

For an example spanning all four products, search for `civic.aid:9` in the
[CIViC bundle](notebooks/civic/bundles/civic-assertion-9-bundle.json).
Follow the VA-Spec statement's `proposition` to its `subject` (a Cat-VRS
categorical variant) and `object` (a GKM-Core disease concept). The subject's
defining allele constraint points to a VRS allele. Collection names and keys
are producer-specific.

## Where to start

When changing one pillar, check whether related documentation, examples,
notebooks, schemas, tests or user stories need updating.

- **Data** — See [contribution guidance](docs/data/contributing.md) for
  provenance, reuse and validation. Native records embed objects. Bundles
  link them with local JSON Pointers. Bulk formats are in development.
  Use unmodified subsets of published data for bundle examples. Preserve
  identifiers, provenance and meaning. Label synthetic examples in
  [user stories](docs/user-stories/contribute.md) clearly. The
  [public bundle repository](docs/data/bundle/repository.md) serves complete
  datasets through `BundleRepository`. Implementer-hosted datasets such as
  ClinVar-GKM have separate download instructions.
  [bundle_examples.py](scripts/bundle_examples.py) discovers CIViC examples.
  ClinVar examples live directly under `docs/data/bundle/`.
- **Tools** — Read the [Toolkit agent guide](src/ga4gh/gkm/bundles/AGENTS.md)
  for loading, model selection and test fixtures.
  Check [API pages](docs/tools/gkm-toolkit/api/) and notebooks listed in
  [gen_notebook_files.py](scripts/gen_notebook_files.py) for affected examples.
- **User stories** — Start with the [vignette guide](docs/user-stories/_template/README.md).
  [vignette_loader.py](scripts/vignette_loader.py) validates frontmatter for
  both `vignette.md` and `vignette/index.md`. Check patterns, catalog filters
  and sidebar navigation when adding a story.

## Testing and linting

Run relevant commands from the repository root with the environment activated.
[tests/conftest.py](tests/conftest.py) blocks live HTTP requests. Use local
fixtures or mock repository responses. Run affected notebooks from a fresh
kernel and verify generated links and downloads after documentation changes.
[Binder](.binder/postBuild) installs the published `ga4gh.gkm` package.
Check that APIs used in notebooks are available in that release before
relying on them in Binder.

| Command | Purpose |
| --- | --- |
| `pytest tests/bundles/unit` | Check individual bundle operations |
| `pytest tests/bundles/integration` | Check loading, containers and pointer resolution |
| `pytest` | Run the full suite with coverage |
| `ruff format --check` | Check formatting without editing files |
| `ruff check` | Check lint rules without editing files |
| `python -m scripts.build_docs && zensical build --clean --strict` | Stage and check the documentation |
