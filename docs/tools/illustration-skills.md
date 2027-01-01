# Sequence Illustration Skills

These three skills let [Claude](https://claude.com) draw accurate pictures of variants
and the reference sequences they sit on. Each one fetches real sequences from NCBI,
computes the bases, pairs and positions, and writes an SVG.

![An insertion in a run of A bases, with its VRS Allele shown as cards, chips, labelled text and short text](../assets/images/skills/vrs-allele.svg)

## Choose a skill

<div class="grid cards" markdown>

- [**vrs-illustrator**](https://github.com/ga4gh/gkm-starter-kit/blob/main/skills/vrs-illustrator/README.md)

    <span class="gkm-standard-label">VRS</span>

    See how VRS represents a variant. Draws the VRS objects, with computed
    identifiers, below the sequence they describe.

- [**breakend-illustrator**](https://github.com/ga4gh/gkm-starter-kit/blob/main/skills/breakend-illustrator/README.md)

    See what was cut, which side was kept, and what was joined. Draws
    translocations, fusions, inversions, deletions and duplications.

- [**sequence-alignment-illustrator**](https://github.com/ga4gh/gkm-starter-kit/blob/main/skills/sequence-alignment-illustrator/README.md)

    See where a position sits on the genome, the transcript and the protein. Draws
    one gene at any scale, from chromosome to codon.

</div>

Each link opens a guide with example requests, commands and limits.

## Install a skill

Download the skill's folder from
[`skills/`](https://github.com/ga4gh/gkm-starter-kit/tree/main/skills), then:

- **Claude Code:** copy the folder into `~/.claude/skills/`, or into `.claude/skills/`
  in a project.
- **Claude app:** zip the folder and upload it as a custom skill. See
  [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Then ask for a picture in your own words, such as "Show the VRS Allele for
NC_000001.11:236900418::AA."

!!! note "You can also run the scripts without Claude"

    Each skill contains a Python script that needs Python 3.11 or later and no
    packages. The guides show the commands.
