# breakend-illustrator

Draws where a sequence breaks, which side of each break is kept, and what the joined sequence looks like. Use it for translocations, fusions, inversions, deletions and duplications.

![A BCR::ABL1 junction: the kept bases of chromosomes 22 and 9, and the joined sequence below them](examples/junction.svg)

## Ask Claude

With the skill installed, describe the picture you want:

- "Draw the junction that keeps chromosome 22 up to 23,310,394 and chromosome 9 from 130,841,784, on GRCh38."
- "Illustrate the inversion NC_000002.11:g.38121110_47669522inv."
- "Show the two breakends made by one break at this position."

Give exact positions. A fusion named only by its genes or cytogenetic bands doesn't say where the break is.

## How a breakend is written

A breakend is an inter-residue position plus the side that is kept, always on the forward strand:

- `end=N` keeps everything to the left of N.
- `start=N` keeps everything to the right of N.

So if the last base you keep is number 23,310,394, write `end=23310394`. If the first base you keep is number 130,841,784, write `start=130841783`, one less. `SKILL.md` has a table for converting VCF breakends.

## Run it yourself

The script is stored inside `SKILL.md`. Run this in the skill's folder to extract it:

```bash
python3 -c 'import re; t=open("SKILL.md").read(); open("breakends.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")'
```

Draw a junction between two sequences:

```bash
python3 breakends.py fetch --a NC_000022.11:end=23310394 --b NC_000009.12:start=130841783 -o m.json
python3 breakends.py draw m.json -o junction.svg
python3 breakends.py draw m.json --detail dots --zoom 12 -o junction_zoom.svg
```

Draw both junctions of an inversion from its HGVS name:

```bash
python3 breakends.py fetch --hgvs NC_000002.11:g.38121110_47669522inv -o inversion.json
python3 breakends.py draw inversion.json -o inversion.svg
```

Draw a single break:

```bash
python3 breakends.py fetch --a NC_000022.11:end=23310394 -o one_break.json
python3 breakends.py draw one_break.json --view cut -o one_break.svg
```

Results: [junction](examples/junction.svg), [junction with a zoom window](examples/junction_zoom.svg), [inversion](examples/inversion.svg), [single break](examples/one_break.svg).

| `fetch` option | Effect |
|---|---|
| `--a`, `--b` | The two breakends. Give only `--a` for a single break |
| `--linker ACGT` | Extra bases found between the two pieces |
| `--hgvs` | An exact `inv`, `del` or `dup` range, in place of `--a` and `--b` |

| `draw` option | Effect |
|---|---|
| `--view` | `junction` (default), or `cut` for one break seen from both strands |
| `--numbering` | `both` (default), `residue`, `inter-residue` or `none` |
| `--detail` | `letters` (default) or `dots`, which fits more bases |
| `--flank N` | Bases on each side of a break: 4 to 60 with letters, 4 to 150 with dots |
| `--zoom N` | With dots, enlarges N bases on each side of the junction and shows their letters |
| `--title` | Replaces the title |

In the junction view, `draw` also prints the junction as a VCF breakend and in the shape of a VRS Adjacency.

It needs Python 3 and no packages. `fetch` needs network access to `eutils.ncbi.nlm.nih.gov`.

## Read the drawing

- A is blue, C red, G green and T yellow.
- Purple marks the first piece and green the second. Faded bases are not in the junction.
- A piece marked "reverse complement" has numbers that run down from left to right.
- A dashed red box marks bases that both sides share. The break could be anywhere in the box and give the same sequence.

## Limits

- It doesn't draw uncertain breakpoints, copy number, circular sequences, or whole derivative chromosomes.
- The printed VRS output has no identifiers. To get them, pass the saved JSON file to [vrs-illustrator](../vrs-illustrator/README.md).
