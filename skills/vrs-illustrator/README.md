# vrs-illustrator

Shows how a variant is represented in the [GA4GH Variation Representation Specification](https://vrs.ga4gh.org) (VRS). It draws the sequence, marks the location on it, and shows the VRS objects below, with computed `ga4gh:` identifiers. It follows VRS 2.1.1.

![An insertion in a run of A bases, with its Allele shown as cards, chips, labelled text and short text](examples/allele_all.svg)

## Ask Claude

With the skill installed, describe the picture you want:

- "Show the VRS Allele for NC_000001.11:236900418::AA."
- "Show HBB c.20A>T as VRS on the genome, transcript and protein."
- "Draw this copy number gain in VRS, as chips and short text only."
- "Draw this VRS JSON."

## Choose a view

Pick one or more views of the same objects. This is one Allele in each:

| View | What it looks like |
|---|---|
| `cards` (default) | A linked card for each class with every field, like an entity diagram |
| `chips` | Nested colored boxes, with a short tag for each class |
| `labelled` | `VA(SL(NC_000001.11, 236900409, 236900418), RLE(11, 1))` |
| `short` | `VA NC_000001.11:236900409..236900418 > 11r1` |

Use `none` to draw the sequence alone. The compact views are a notation made for this skill and are not part of the VRS specification. `SKILL.md` explains the symbols.

## Run it yourself

The script is stored inside `SKILL.md`. Run this in the skill's folder to extract it:

```bash
python3 -c 'import re; t=open("SKILL.md").read(); open("vrs.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")'
```

Use `make` to build the objects and `draw` to illustrate them:

```bash
python3 vrs.py make NC_000001.11:236900418::AA -o allele.json
python3 vrs.py draw allele.json --objects cards,chips,labelled,short -o allele_all.svg
```

| To show | Give `make` |
|---|---|
| Allele | `NC_000001.11:236900418::AA`, or an HGVS g., m., n., c. or p. expression |
| CisPhasedBlock | `'NM_000518.5:c.20A>T' 'NM_000518.5:c.9_10insT' --cis` |
| SequenceLocation | `NC_000001.11:start=100000,end=100010` |
| CopyNumberCount | `NC_000017.11:start=43044294,end=43125364 --copies 3` |
| CopyNumberChange | `NC_000017.11:start=43044294,end=43125364 --change gain` |
| Adjacency | `--join NC_000022.11:end=23310394 NC_000009.12:start=130841783` |
| DerivativeMolecule, or any other VRS object | A JSON file, such as [derivative_9_22.json](examples/derivative_9_22.json) |

Add `-o file.json` to each. For an uncertain location, write a range such as `start=?..43044294`. For an uncertain copy number, write `--copies '3..?'`.

`draw` takes `--objects` for the views, `--numbering` (`both`, `residue`, `inter-residue` or `none`) and `--title`.

### Start from the other two skills

A gene file from [sequence-alignment-illustrator](../sequence-alignment-illustrator/README.md) shows one variant on the genome, transcript and protein. For an intronic variant, it gives a RelativeAllele:

```bash
python3 vrs.py make 'c.20A>T' --model HBB.json -o sickle.json
python3 vrs.py make 'c.92+1G>A' --model HBB.json -o splice.json
```

A junction file from [breakend-illustrator](../breakend-illustrator/README.md) becomes an Adjacency:

```bash
python3 vrs.py make m.json -o adjacency.json
```

Results: [sickle cell variant at three levels](examples/sickle.svg), [splice site variant](examples/splice.svg), [adjacency](examples/adjacency.svg), [copy number](examples/copies.svg).

It needs Python 3.11 or later and no packages, plus network access to `eutils.ncbi.nlm.nih.gov`.

## Good to know

- Locations are inter-residue and on the forward strand of the named sequence. HGVS base N is `start=N-1,end=N`.
- Alleles made from SPDI or HGVS are fully justified (VOCA). Objects imported as JSON are drawn as given.
- In a RelativeAllele, `baseState` and `mappedState` hold the new sequence on each strand, not the reference. For a gene on the reverse strand they are reverse complements.
- VRS 2.1 uses the smallest repeat unit. vrs-python 2.3.3 uses the largest, so identifiers for some repeat insertions differ.
- Some VRS classes are still drafts and may change.
- The script inside `SKILL.md` uses shortened names to fit a size limit, so it is hard to read.
