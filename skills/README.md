# Reference sequence illustration skills

Three Claude skills that draw accurate pictures of genomic reference sequences. Each one fetches real sequences from NCBI, computes the bases, base pairs and positions, and writes an SVG.

| Skill | Question it answers | You give it | You get |
|---|---|---|---|
| [sequence-alignment-illustrator](sequence-alignment-illustrator/README.md) | Where does this position sit on the genome, the transcript and the protein? | A transcript, and optionally a position or single-base variant | One gene drawn from chromosome to amino acid |
| [breakend-illustrator](breakend-illustrator/README.md) | What was cut, which side was kept, and what was joined? | One or two breakpoints, or an HGVS inversion, deletion or duplication | The sequence around each break and the joined result |
| [vrs-illustrator](vrs-illustrator/README.md) | How does GA4GH VRS represent this variant? | An SPDI or HGVS expression, a location, or VRS JSON | The VRS objects, with computed identifiers, below the sequence they describe |

## Which one to use

- **To explain a gene, codon, splice site or numbering system,** use sequence-alignment-illustrator.
- **To explain a translocation, fusion or inversion,** use breakend-illustrator.
- **To explain VRS classes and identifiers,** use vrs-illustrator. It is also the one for small insertions and deletions, copy number, and variants on the same copy of a chromosome.

They share the same base colors, and all three can show residue numbers, inter-residue numbers, both or neither.

## Using them together

Each skill works alone. vrs-illustrator can also read the JSON files that the other two save:

- A gene file from sequence-alignment-illustrator lets it show one variant on the genome, transcript and protein.
- A junction file from breakend-illustrator lets it show the same junction as a VRS Adjacency.

## Install

Each folder is a complete skill.

- **Claude Code:** copy the folder into `~/.claude/skills/`, or into `.claude/skills/` in a project. See [Extend Claude with skills](https://code.claude.com/docs/en/skills).
- **Claude app:** zip the folder and upload it as a custom skill. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

The scripts use only the Python standard library. Python 3.11 or later runs all three. Fetching sequences needs network access to `eutils.ncbi.nlm.nih.gov`, so allow that host if Claude's network access is restricted.
