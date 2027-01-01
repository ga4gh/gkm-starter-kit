# sequence-alignment-illustrator

Draws how one transcript lines up from chromosome to gene to spliced RNA to protein. It can also trace a position or single-base variant through every level.

![The sickle cell variant, c.20A>T in HBB, traced from chromosome 11 to codon 7 of the protein](examples/HBB_residue.svg)

## Ask Claude

With the skill installed, describe the picture you want:

- "Show how HBB c.20A>T maps from the genome to the protein."
- "Draw the whole HBB gene, then zoom in on exon 2."
- "Show the splice site at c.92+1 with inter-residue numbering only."

If you name a gene without a transcript, Claude uses its MANE Select transcript and tells you which one.

## Choose a scale

| Scale | What it shows | Example |
|---|---|---|
| `gene` | Chromosome, gene, RNA and protein as bars, to scale | [HBB_gene.svg](examples/HBB_gene.svg) |
| `zoom` | The whole gene, with framed windows enlarged below it: lines, then colored dots, then letters | [HBB_zoom.svg](examples/HBB_zoom.svg) |
| `ladder` (default) | The full path from chromosome to single residues, with long stretches collapsed | [HBB_ladder.svg](examples/HBB_ladder.svg) |
| `residue` | A close-up of the bases and codons around one position | [HBB_residue.svg](examples/HBB_residue.svg) |

## Run it yourself

The script is stored inside `SKILL.md`. Run this in the skill's folder to extract it:

```bash
python3 -c 'import re; t=open("SKILL.md").read(); open("seqalign.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")'
```

Fetch a transcript once, then draw it as many times as you like:

```bash
python3 seqalign.py fetch NM_000518.5 -o HBB.json
python3 seqalign.py draw HBB.json --scale gene -o HBB_gene.svg
python3 seqalign.py draw HBB.json --scale zoom --focus 'c.20A>T' -o HBB_zoom.svg
python3 seqalign.py draw HBB.json --focus 'c.20A>T' -o HBB_ladder.svg
python3 seqalign.py draw HBB.json --scale residue --focus 'c.20A>T' --flank 12 -o HBB_residue.svg
```

With `--focus`, `draw` also prints the position on GRCh37, GRCh38, the RefSeqGene record, the transcript and the protein.

| Option | Effect |
|---|---|
| `--focus` | The position to trace, such as `c.20`, `c.20A>T`, `c.-12`, `c.*5`, `c.92+1`, `n.70` or `p.Glu7` |
| `--numbering` | `both` (default), `residue`, `inter-residue` or `none` |
| `--flank N` | Bases to show on each side of the focus |
| `--window` | A region to enlarge in the zoom scale, such as `exon2` or `c.100..c.130`. Repeat it to go deeper |
| `--detail dots` | Colored dots in place of letters, for a narrower ladder or residue drawing |
| `--width N` | Width of a gene or zoom drawing (default 1240) |
| `--build37` | Adds a GRCh37 track to the ladder and residue scales |
| `--rna U` | Writes U in the RNA. The default is T, as in RefSeq |
| `--title` | Replaces the title |

It needs Python 3.8 or later and no packages. `fetch` needs network access to `eutils.ncbi.nlm.nih.gov`.

## Read the drawing

- A is blue, C red, G green, and T or U yellow.
- Inter-residue numbers sit between bases and start at 0. Residue numbers sit over bases, on grey, and start at 1.
- The forward strand is on top, except in the zoom scale, which follows the gene from 5' to 3'.
- The gene's own strand is shaded purple. Dotted lines join each amino acid to its three bases.

## Checks and limits

- `fetch` stops if the exons don't match the transcript record, or if the translated protein differs from NCBI's.
- `draw` stops if the reference base or amino acid you give is wrong for that position.
- It doesn't draw insertions, deletions, copy number, haplotypes, or transcripts that align to the genome with gaps. For breakpoints, use [breakend-illustrator](../breakend-illustrator/README.md). For small insertions and deletions, copy number or phased variants, use [vrs-illustrator](../vrs-illustrator/README.md).
