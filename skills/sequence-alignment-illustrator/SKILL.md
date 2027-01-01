---
name: "sequence-alignment-illustrator"
description: "Use to illustrate how genome, gene, transcript and protein sequences align, at any scale from chromosome to codon, or to trace a variant or position (c., n., p.) across reference sequences."
---

# Sequence alignment illustrator

Draws one transcript aligned from chromosome to gene to spliced RNA to protein, as an SVG. The sequences come from NCBI and the letters, pairs, codons and numbers are computed. Do not draw or edit them by hand, because a plausible wrong base is hard to spot.

## Set up

The renderer is the only `python` block at the end of this file. Extract it, do not retype it. Put this skill's base directory in place of SKILL_DIR:

```bash
python3 -c 'import re,sys; t=open(sys.argv[1]).read(); open("seqalign.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")' SKILL_DIR/SKILL.md
```

It needs Python 3.8 or later and no packages. `fetch` needs network access to eutils.ncbi.nlm.nih.gov.

## Use

```bash
python3 seqalign.py fetch NM_000518.5 -o HBB.json
python3 seqalign.py draw HBB.json --focus 'c.20A>T' -o HBB.svg
```

If the person names a gene and no transcript, use its MANE Select transcript, look up the current version, and say which one you used.

| Scale | Shows | Good for |
|---|---|---|
| `--scale gene` | Chromosome, locus, RNA and protein as bars, to scale | Overview, genes with many exons |
| `--scale zoom` | Whole gene, then framed windows enlarged below it | From an overview to the detail of one region |
| `--scale ladder` (default) | Chromosome down to single residues, with long stretches collapsed to grey blocks that state their length | Explaining the whole path |
| `--scale residue --focus X --flank N` | Close-up of N bases on each side of X | One variant, codon or splice site |

| Option | Effect |
|---|---|
| `--numbering both` (default), `inter-residue`, `residue`, `none` | Turns each numbering system on or off, on every track and in the position box |
| `--focus` | Traces one position through every track: `c.20`, `c.20A>T`, `c.-12`, `c.*5`, `c.92+1`, `n.70`, `p.Glu7` |
| `--build37` | Adds a GRCh37 track above GRCh38 (ladder and residue scales) |
| `--rna U` | Writes U in the RNA. The default is T, as in RefSeq records |
| `--title` | Replaces the title |

### Zooming out

Each view of `--scale zoom` draws solid lines (over 387 bases), coloured dots (89 to 387) or lettered circles.

- `--window` enlarges a region: `exon2`, or `c.100..c.130`. Repeat it to go deeper. Without it, windows centre on `--focus`.
- `--width N` (default 1240) sets the zoom or gene drawing's width. Wider keeps dots or letters over more bases.
- `--detail dots` narrows the ladder and residue scales by drawing dots.

An amino acid is drawn only if its whole codon is in the window.

## Conventions

- A is blue, C red, G green, T and U yellow. The two DNA strands always pair A with T and C with G.
- Inter-residue numbers sit between residues and start at 0. The interval [69, 70) holds one residue.
- Residue numbers sit over residues in a grey band and start at 1. On a coding RNA they are HGVS c. numbers.
- The forward strand is on top, 5' to 3'. The gene's strand is shaded purple. A reverse-strand gene gets a "reverse complement" band, below which left and right swap.
- Small dots use the same four colours.
- Exons are boxed, or shaded purple in zoom. An exon that runs past the edge of a close-up is left open at that end.
- Each amino acid hangs from its three bases. A codon split by an intron is drawn from the spliced RNA.

## Check before you share

- `fetch` stops if the exons do not match the transcript record, or if the translation differs from the NCBI protein. Report the message. Do not work around it.
- Pass on any `note:` line, such as transcript bases that differ from the genome.
- `draw` refuses a reference base or residue that does not match. That usually means a wrong transcript version or position, so ask or look it up.
- Render the SVG to an image and look at it. Deliver the SVG, plus a PNG at 4x size, which keeps small dots smooth.

## Sequences that are not in NCBI

Write the JSON by hand for a teaching example. All coordinates are 0-based inter-residue. `sequence` and `exons` are on the gene's own strand, `cds` counts along the spliced RNA and includes the stop codon, and `start` is the lowest chromosome coordinate.

```json
{"gene": "TOY", "strand": "+", "accession": "chrT", "start": 100,
 "sequence": "GGCATGCCTGGAGTAAGTCCTTTCAGCAATATCCTGGTCCTTAAGG",
 "exons": [[0, 12], [26, 46]], "cds": [3, 30]}
```

## Not covered

Insertions, deletions, copy number, breakends, haplotypes, and transcripts that align to the genome with gaps. Say so rather than adapting a drawing.

## Renderer

```python
#!/usr/bin/env python3
"""Draw genome > gene > transcript > protein alignments as SVG. Standard library only."""
import argparse, json, re, sys, time, urllib.parse, urllib.request

EUT = "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/"
COMP = str.maketrans("ACGTN", "TGCAN")
AAS = "FFLLSSSSYY**CC*WLLLLPPPPHHQQRRRRIIIMTTTTNNKKSSRRVVVVAAAADDEEGGGG"
CODE = {a + b + c: AAS[16 * i + 4 * j + k] for i, a in enumerate("TCAG")
        for j, b in enumerate("TCAG") for k, c in enumerate("TCAG")}
AA3 = dict(zip("ACDEFGHIKLMNPQRSTVWY*", "Ala Cys Asp Glu Phe Gly His Ile Lys Leu Met Asn Pro "
               "Gln Arg Ser Thr Val Trp Tyr Ter".split()))
revcomp = lambda s: s.translate(COMP)[::-1]

# ---- model
class Model:
    """Everything is stored on the gene's own strand, 0-based inter-residue, 0 = first transcribed base."""
    def __init__(s, d):
        s.d = d; s.seq = d["sequence"].upper().replace("U", "T"); s.n = len(s.seq)
        s.exons = [tuple(e) for e in d["exons"]]; s.minus = d["strand"] == "-"
        if set(s.seq) - set("ACGTN"): sys.exit("sequence may hold only A, C, G, T (or U) and N")
        s.tx0, t = [], 0
        for a, b in s.exons: s.tx0.append(t); t += b - a
        s.txlen = t; s.rna = "".join(s.seq[a:b] for a, b in s.exons)
        s.cds = tuple(d["cds"]) if d.get("cds") else None
        last = 0
        for a, b in s.exons:
            if not last <= a < b <= s.n: sys.exit(f"bad exon {a}-{b}: exons must be ascending, on the gene strand, inside 0-{s.n}")
            last = b
        s.prot = ""
        if s.cds:
            c = s.rna[s.cds[0]:s.cds[1]]
            if len(c) % 3: sys.exit(f"CDS length {len(c)} is not a multiple of 3")
            s.prot = "".join(CODE.get(c[i:i + 3], "X") for i in range(0, len(c), 3))
            if s.prot[-1:] != "*" or "*" in s.prot[:-1]: sys.exit("CDS does not end at its first stop codon")
            if d.get("protein") and d["protein"].rstrip("*") != s.prot[:-1]: sys.exit("translation differs from the supplied protein")
            if c[:3] != "ATG": print("note: CDS does not start with ATG", file=sys.stderr)
    def g(s, p, start=None):  # gene boundary -> chromosome boundary
        st = s.d["start"] if start is None else start
        return st + s.n - p if s.minus else st + p
    def to_gene(s, t):  # transcript residue -> gene residue
        for (a, b), t0 in zip(s.exons, s.tx0):
            if t0 <= t < t0 + b - a: return a + t - t0
        sys.exit("position is outside the transcript")
    def to_tx(s, p):  # gene residue -> transcript residue or None
        for (a, b), t0 in zip(s.exons, s.tx0):
            if a <= p < b: return t0 + p - a
    def cname(s, t):  # HGVS c. number of a transcript residue
        if not s.cds: return str(t + 1)
        a, b = s.cds
        return str(t - a) if t < a else "*" + str(t - b + 1) if t >= b else str(t - a + 1)

def parse_focus(m, txt):
    """c.20 | c.20A>T | c.-12 | c.*5 | c.92+1 | n.70 | p.7 | p.Glu7"""
    r = re.fullmatch(r"p\.\(?([A-Za-z*]{3}|[A-Z*])?(\d+)([A-Za-z*]+)?\)?", txt)
    if r:
        k = int(r[2]) - 1
        if not m.cds or not 0 <= k < len(m.prot): sys.exit("residue is outside the protein")
        if r[1] and r[1] not in (m.prot[k], AA3.get(m.prot[k])): sys.exit(f"reference residue {k+1} is {AA3.get(m.prot[k])}, not {r[1]}")
        if r[3]: sys.exit("give a change at the c. level, such as c.20A>T")
        t = m.cds[0] + 3 * k
        if m.to_gene(t + 2) - m.to_gene(t) != 2: sys.exit(f"codon {k+1} is split between two exons; trace one of its bases, c.{3*k+1} to c.{3*k+3}")
        return dict(p=m.to_gene(t), span=3, t=t, alt=None, name=txt)
    r = re.fullmatch(r"([cn])\.([-*]?)(\d+)([+-]\d+)?(?:([ACGT])>([ACGT]))?", txt)
    if not r: sys.exit(f"cannot read position {txt}; use forms such as c.20A>T, c.-12, c.*5, c.92+1, n.70, p.Glu7")
    n = int(r[3]); off = int(r[4] or 0)
    if r[1] == "n" or not m.cds: t = n - 1
    else: t = m.cds[0] - n if r[2] == "-" else m.cds[1] + n - 1 if r[2] == "*" else m.cds[0] + n - 1
    if r[1] == "c" and m.cds and not r[2] and n > m.cds[1] - m.cds[0]: sys.exit("position is past the stop codon; use c.*N")
    p = m.to_gene(t) + off
    if off and any(m.to_tx(q) is not None for q in range(min(p, p - off + 1), max(p, p - off - 1) + 1)): sys.exit("that offset is not intronic")
    if not 0 <= p < m.n: sys.exit("position is outside the gene")
    if r[5] and m.seq[p] != r[5]: sys.exit(f"reference base at {txt} is {m.seq[p]}, not {r[5]}")
    return dict(p=p, span=1, t=None if off else t, alt=r[6], name=txt)

def describe(m, f):
    """The same position named on every sequence."""
    p, sp = f["p"], f["span"]; d = m.d; q = m.seq[p:p + sp]; out = []
    def gline(acc, start, minus):
        a, b = (start + m.n - p - sp, start + m.n - p) if minus else (start + p, start + p + sp)
        r, v = (revcomp(q), f["alt"] and revcomp(f["alt"])) if minus else (q, f["alt"])
        h = f"g.{b}{r}>{v}" if v else f"g.{b}" if sp == 1 else f"g.{a+1}_{b}"
        return f"{acc}:{h}", f"[{a}, {b})"
    if d.get("alt"): out.append((d["alt"]["label"],) + gline(d["alt"]["accession"], d["alt"]["start"], m.minus))
    out.append((d.get("assembly", "Genome"),) + gline(d.get("accession", "chr"), d["start"], m.minus))
    if d.get("refseqgene"): out.append(("RefSeqGene",) + gline(d["refseqgene"]["accession"], d["refseqgene"]["start"], False))
    if f["t"] is not None:
        t = f["t"]; h = ("c." if m.cds else "n.") + m.cname(t)
        h += f"{q}>{f['alt']}" if f["alt"] else "" if sp == 1 else "_" + m.cname(t + sp - 1)
        out.append(("Transcript", f"{d.get('transcript','RNA')}:{h}", f"[{t}, {t+sp})"))
        if m.cds and m.cds[0] <= t < m.cds[1]:
            k = (t - m.cds[0]) // 3; h = AA3.get(m.prot[k], "Xaa") + str(k + 1)
            if f["alt"]:
                c0 = m.cds[0] + 3 * k; c = list(m.rna[c0:c0 + 3]); c[t - c0] = f["alt"]; v = CODE["".join(c)]
                h = f"({h}{'=' if v == m.prot[k] else AA3[v]})" if k else "(Met1?)"
            out.append(("Protein", f"{d.get('protein_id','protein')}:p.{h}", f"[{k}, {k+1})"))
    else: out.append(("Transcript", f"{d.get('transcript','RNA')}:{f['name']}", "intronic, not in the RNA"))
    return out

def parse_window(m, txt):
    """exon2, or two positions such as c.1..c.60, given 5' to 3'"""
    r = re.fullmatch(r"exon(\d+)", txt)
    if r:
        if not 0 < int(r[1]) <= len(m.exons): sys.exit(f"the transcript has {len(m.exons)} exons")
        return m.exons[int(r[1]) - 1]
    q = [parse_focus(m, t) for t in txt.split("..")]
    if len(q) != 2 or q[1]["p"] + q[1]["span"] - q[0]["p"] < 5: sys.exit("a window is exonN or c.1..c.60 (5' to 3', at least 5 residues)")
    return q[0]["p"], q[1]["p"] + q[1]["span"]

def tiers(m, f, wins):
    """Zoom steps, whole gene first."""
    out = [(0, m.n)]
    for a, b in wins:
        if not out[-1][0] <= a < b <= out[-1][1]: sys.exit("each window must lie inside the one before it")
        out.append((a, b))
    if f and not wins:
        for s in ([int((m.n * 150) ** .5)] if m.n > 12000 else []) + [150, 72]:
            if s < .6 * (out[-1][1] - out[-1][0]): a = min(max(0, f["p"] + f["span"] // 2 - s // 2), m.n - s); out.append((a, a + s))
    return out

# ---- windows and layout
def windows(m, f, flank, scale):
    n = m.n; w = []
    if f: w.append((f["p"] - flank, f["p"] + f["span"] + flank))
    if scale == "ladder":
        w += [(0, flank), (n - flank, n)]
        if m.cds:
            a, b = m.to_gene(m.cds[0]), m.to_gene(m.cds[1] - 1) + 1
            w += [(a - 3, a + 9), (b - 9, b + 3)]
        nx = len(m.exons); keep = range(nx - 1)
        if nx > 4:  # many exons: junctions next to the focus (or first ones) only
            p = f["p"] if f else 0
            i = max([j for j, e in enumerate(m.exons) if e[0] <= p] or [0]); keep = [j for j in (i - 1, i) if 0 <= j < nx - 1]
        for j in keep: w += [(m.exons[j][1] - flank, m.exons[j][1] + flank), (m.exons[j + 1][0] - flank, m.exons[j + 1][0] + flank)]
    if not w: sys.exit("--scale residue needs --focus")
    snap = []
    for a, b in w:  # grow to whole codons so amino acids are never cut
        a, b = max(0, a), min(n, b)
        for _ in range(2):
            t = m.to_tx(a)
            if m.cds and t is not None and m.cds[0] <= t < m.cds[1] and (t - m.cds[0]) % 3 and m.to_tx(a - 1) is not None: a -= 1
            t = m.to_tx(b - 1)
            if m.cds and t is not None and m.cds[0] <= t < m.cds[1] and (t - m.cds[0]) % 3 != 2 and b < n and m.to_tx(b) is not None: b += 1
        snap.append((a, b))
    out = []
    for a, b in sorted(snap):
        if out and a - out[-1][1] < 6: out[-1] = (out[-1][0], max(b, out[-1][1]))
        else: out.append((a, b))
    return out

class Lay:
    """Horizontal layout: residue windows separated by fixed-width gaps for elided sequence."""
    def __init__(s, items, x0, pitch, gap=46):
        s.items, x = [], x0
        for k, a, b in items:
            w = (b - a) * pitch if k == "w" else gap
            s.items.append((k, a, b, x, x + w)); x += w
        s.x0, s.x1, s.pitch = x0, x, pitch
    def x(s, p):
        for k, a, b, l, r in s.items:
            if a <= p <= b: return l + (r - l) * (p - a) / (b - a)
        return s.x0 if p < s.items[0][1] else s.x1
    def shown(s, i): return any(k == "w" and a <= i < b for k, a, b, *_ in s.items)

def gene_items(m, ws, full):
    it, last = [], 0 if full else ws[0][0]
    for a, b in ws:
        if a > last: it.append(("g", last, a))
        it.append(("w", a, b)); last = b
    if full and last < m.n: it.append(("g", last, m.n))
    return it

def rna_items(m, items):
    out = []
    for k, a, b in items:
        for (ea, eb), t0 in zip(m.exons, m.tx0):
            l, r = max(a, ea), min(b, eb)
            if l >= r: continue
            l, r = t0 + l - ea, t0 + r - ea
            if out and out[-1][0] == k and out[-1][2] == l: out[-1] = (k, out[-1][1], r)
            else: out.append((k, l, r))
    return out

# ---- drawing
FILL = dict(A="#b2d6ef", C="#ffbbb1", G="#c7e8ac", T="#ffeca9", U="#ffeca9", N="#eeeeee")
LINE = dict(A="#0c7cba", C="#c92d39", G="#7ab648", T="#fcc438", U="#fcc438", N="#888888")
INK = dict(A="#07547f", C="#8f1420", G="#3f6b1f", T="#7a5800", U="#7a5800", N="#444444")
RED, PUR, GREY = "#c92d39", "#d1bcd2", "#e9e9e9"

class Draw:
    def __init__(s): s.o, s.top = [], []
    def add(s, t, top=False): (s.top if top else s.o).append(t)
    def line(s, x1, y1, x2, y2, c="#000", w=1, dash="", top=False):
        s.add(f'<line x1="{x1:.1f}" y1="{y1:.1f}" x2="{x2:.1f}" y2="{y2:.1f}" stroke="{c}" stroke-width="{w}"' + (f' stroke-dasharray="{dash}"' if dash else "") + "/>", top)
    def rect(s, x, y, w, h, f="none", c="none", sw=1): s.add(f'<rect x="{x:.1f}" y="{y:.1f}" width="{max(w,.5):.1f}" height="{h:.1f}" fill="{f}" stroke="{c}" stroke-width="{sw}"/>')
    def exon(s, a, b, y, left, right):  # an end that runs past the drawing stays open
        s.rect(a, y - 10, b - a, 20, PUR); s.line(a, y - 10, b, y - 10, w=1.4); s.line(a, y + 10, b, y + 10, w=1.4)
        for x, ok in ((a, left), (b, right)):
            if ok: s.line(x, y - 10, x, y + 10, w=1.4)
    def poly(s, pts, f): s.add('<polygon points="' + " ".join(f"{x:.1f},{y:.1f}" for x, y in pts) + f'" fill="{f}"/>')
    def text(s, x, y, t, size=11, a="middle", c="#000", b=False, i=False, rot=0, top=False):
        t = str(t).replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
        s.add(f'<text x="{x:.1f}" y="{y:.1f}" font-size="{size}" text-anchor="{a}" fill="{c}"' + (' font-weight="bold"' if b else "") + (' font-style="italic"' if i else "") + (f' transform="rotate({rot} {x:.1f} {y:.1f})"' if rot else "") + f">{t}</text>", top)
    def bead(s, x, y, ch, r=6.6, f=None, l=None, ink=None):
        s.add(f'<circle cx="{x:.2f}" cy="{y:.1f}" r="{r:.3g}" fill="{f or (FILL if r > 6 else LINE).get(ch, "#eee")}" stroke="{l or LINE.get(ch, "#888")}" stroke-width="{1.6 if r > 6 else .5 if f else 0}"/>')
        if r > 6: s.text(x, y + 3.1, ch, 8.6, b=True, c=ink or INK.get(ch, "#333"))
    def end(s, x, y, five):
        s.add(f'<circle cx="{x:.1f}" cy="{y:.1f}" r="4" fill="{"#000" if five else "#fff"}" stroke="#000" stroke-width="1.5"/>')

def strand(D, lay, y, ch, X, left5, ends=True):
    a, b = sorted((X(lay.x0), X(lay.x1)))
    D.line(a - 14, y, b + 14, y, w=1.3, dash="2 2")
    for k, s, e, l, r in lay.items:
        if k == "w":
            D.line(X(l), y, X(r), y, *(("#000", 1.5) if lay.pitch > 12 else ("#fff", lay.pitch)))
            for i in range(s, e): D.bead(X(l + (i - s + .5) * lay.pitch), y, ch(i), min(6.6, lay.pitch * .42))
    if ends:
        D.end(a - 18, y, left5); D.end(b + 18, y, not left5)
        D.text(a - 28, y + 4, "5'" if left5 else "3'", 11, "end", b=True); D.text(b + 28, y + 4, "3'" if left5 else "5'", 11, "start", b=True)

def gaps(D, lay, y1, y2, X, lab, dy=0):
    for k, s, e, l, r in lay.items:
        if k == "g":
            a, b = sorted((X(l), X(r))); D.rect(a + 2, y1, b - a - 4, y2 - y1, "url(#gap)")
            for j, t in enumerate(lab(s, e)): D.text((a + b) / 2, (y1 + y2) / 2 + dy - 1 + 9 * j, t, 8, c="#222")

def numbers(D, lay, y, val, X, num, hgvs=None):
    """Number rows above a bead row centred at y. Inter-residue numbers sit on the boundaries between residues,
    residue numbers sit in a grey band centred over residues. Full value at window starts and tens, last digit elsewhere."""
    y -= 12; h = 0
    big = max(abs(val(q)) for it in lay.items if it[0] == "w" for q in it[1:3]); tall = 6 + 4.6 * len(f"{big:,}")
    def row(yy, per, col):
        for k, s, e, l, r in lay.items:
            if k != "w": continue
            pts = sorted(per(s, e, l)); tens = [i for i, q in enumerate(pts) if q[1] % 10 == 0]
            for i, (x, v) in enumerate(pts):
                if v % 10 == 0 or (i == 0 and not any(j * lay.pitch < 22 for j in tens)): D.text(x + 2.5, yy, f"{v:,}", 7.5, "start", rot=-90, b=True)
                elif lay.pitch > 12: D.text(x, yy, v % 10, 6.5, c=col)
    if "inter" in num:
        row(y, lambda s, e, l: [(X(l + (p - s) * lay.pitch), val(p)) for p in range(s, e + 1)], "#555"); h = tall + 3
    if "residue" in num:
        a, b = sorted((X(lay.x0), X(lay.x1))); hh = 25 if hgvs else tall + 2; yy = y - h; D.rect(a, yy - hh, b - a, hh, GREY)
        if hgvs:
            D.text(a - 6, yy - hh / 2 + 6, hgvs[0], 10, "end", b=True)
            for k, s, e, l, r in lay.items:
                for i in (q for q in range(s, e) if lay.pitch > 12 or int(hgvs[1](q).strip("*")) % 10 == 0) if k == "w" else (): D.text(l + (i - s + .5) * lay.pitch + 2.6, yy - 4, hgvs[1](i), 7.5, "start", rot=-90, c="#333")
        else: row(yy - 3, lambda s, e, l: [(X(l + (p - s + .5) * lay.pitch), max(val(p), val(p + 1))) for p in range(s, e)], "#333")

def head(lay, val, num, hgvs=False):  # height that numbers() will use
    big = max(abs(val(q)) for it in lay.items if it[0] == "w" for q in it[1:3]); t = 6 + 4.6 * len(f"{big:,}")
    return 12 + (t + 3 if "inter" in num else 0) + ((25 if hgvs else t + 2) if "residue" in num else 0)

def lab_elided(m):
    def f(s, e):
        n = sum(1 for a, b in m.exons if s <= a and b <= e)
        return [f"{e-s:,} nt"] + ([f"+{n} exon{'s' * (n > 1)}"] if n else [])
    return f

# ---- zoom panels
NAVY = "#1d4f91"
def fit(a, b, L, width): k = min(16, width / (b - a)); return k, L + (width - k * (b - a)) / 2
def step(k): return next(s * 10 ** e for e in range(10) for s in (1, 2, 5) if s * 10 ** e * k >= 64)

def rule(D, y, marks, x0, x1, band):
    """Position markers ending at y: (x, label, first choice)."""
    if band: D.rect(x0, y - 15, x1 - x0, 15, GREY)
    put = []
    for x, t, _ in sorted(marks, key=lambda q: (not q[2], q[0])):
        D.line(x, y - 4, x, y, "#555", .8); w = 2.4 * len(t) + 4
        if all(abs(x - u) > w + v for u, v in put): put.append((x, w)); D.text(x, y - 5.5, t, 8, c="#222")

def panel(D, m, a, b, y, L, width, num, rna, f, name, nxt, label, tr):
    """Gene residues a to b on one scale"""
    k, x0 = fit(a, b, L, width); x1 = x0 + k * (b - a); X = lambda p: x0 + (p - a) * k; d = m.d; let, pt = k >= 14, k >= 3.2; r = min(6.6, k * .42); st = step(k); same = lambda p: p; ink = "#fff" if pt and not let else "#000"
    gap, half, hr, w = (32, 10, 10, 1.5) if let else (2 * r + 11, r + 3, r + 3, 2 * r + 1.5) if pt else (7, 5, 9, 2.4); H = 16 * len(num)
    def rows(yy, inter, res):
        if "inter" in num: rule(D, yy, inter, x0, x1, False); yy -= 16
        if "residue" in num: rule(D, yy, res, x0, x1, True)
    D.text(L, y + 14, f"{name}: {b-a:,} bases, " + ("lettered circles" if let else "one dot each" if pt else "solid lines"), 13, "start", b=True)
    lay = Lay([("w", a, b)], x0, k); yt = y + 38 + (head(lay, m.g, num) if let else H); yb = yt + gap; top = yt - half - 4
    seg = [(max(a, s), min(b, e), t + max(a, s) - s, i + 1) for i, ((s, e), t) in enumerate(zip(m.exons, m.tx0)) if max(a, s) < min(b, e)]
    for s, e, *_ in seg: D.rect(X(s), yt - half, X(e) - X(s), gap + 2 * half, PUR)
    if let: numbers(D, lay, yt, m.g, same, num)
    else: rows(yt - half - 2, [(X(p), f"{m.g(p):,}", 0) for p in range(a, b + 1) if m.g(p) % st == 0], [(X(p + .5), f"{v:,}", 0) for p in range(a, b) for v in [max(m.g(p), m.g(p + 1))] if v % st == 0])
    label(yt + 4, "DNA", d.get("accession", ""), *(["numbers run down: reverse strand"] if m.minus else []))
    for yy, seq in ((yt, m.seq[a:b]), (yb, m.seq[a:b].translate(COMP))):
        D.line(x0, yy, x1, yy, ink, w)
        for x, s in ((x0, -1), (x1, 1)):
            D.line(x, yy, x + 8 * s, yy, w=1.2, dash="2 2")
            if yy == yt or pt: D.text(x + 12 * s, yy + 4, "5'" if (yy == yt) == (s < 0) else "3'", 10, "end" if s < 0 else "start", b=True)
        for i, c in enumerate(seq if pt else ""):
            if yy == yb: D.line(X(a + i + .5), yt + r, X(a + i + .5), yb - r, *(("#000", 1, "1.5 2.5") if let else ("#888", .6)))
            D.bead(X(a + i + .5), yy, c, r)
    y = yb + half; rl = Lay([], x0, k); rl.x1 = x1; rl.items = [("w", t, t + e - s, X(s), X(e)) for s, e, t, _ in seg]
    yr = y + 30 + (head(rl, same, num, True) if let and seg else H); label(yr + 4, "RNA", d.get("transcript", ""), "introns dashed")
    D.line(X(max(a, m.exons[0][0])), yr, X(min(b, m.exons[-1][1])), yr, "#777", 1, "3 3")
    if not seg: D.text((x0 + x1) / 2, yr - 6, "intron: not in the RNA", 10, i=True, c="#555")
    at = lambda t: next((X(s + t - u) for s, e, u, _ in seg if u <= t < u + e - s), None)
    c0, c1 = m.cds or (0, 0); cd = [(u, v) for s, e, t, _ in seg for u, v in [(max(t, c0), min(t + e - s, c1))] if u < v]
    for s, e, t, i in seg:
        D.rect(X(s), y, X(e) - X(s), yr - y, "#f4eff5"); D.rect(X(s), yr - half, X(e) - X(s), 2 * half, PUR)
        if X(e) - X(s) > 40: D.text((X(s) + X(e)) / 2, y + 13, f"exon {i}", 10, i=True)
    for u, v in () if pt else cd: D.rect(at(u), yr - 9, (v - u) * k, 18, PUR)
    for s, e, *_ in seg:
        D.line(X(s), yr, X(e), yr, ink, w)
        for i in range(s, e) if pt else (): D.bead(X(i + .5), yr, m.seq[i].replace("T", rna), r)
    if let and seg: numbers(D, rl, yr, same, same, num, ("c." if m.cds else "n.", m.cname))
    elif seg:
        c = [(at(t + i), t + i, m.cname(t + i)) for s, e, t, _ in seg for i in range(e - s)]
        rows(yr - hr - 2, [(x, f"{t:,}", 0) for x, t, _ in c if t % st == 0], [(x + k / 2, ("c." if m.cds else "n.") + n, n in ("1", "*1")) for x, _, n in c if n == "1" or int(n.strip("*")) % st == 0])
    for t, nm in ((c0, "start"), (c1 - 3, "stop")) if m.cds else ():
        if at(t) is not None: D.text(at(t) + 1.5 * k, yr + hr + 10, nm, 9, b=True)
    P, Q, T = (f["p"], f["p"] + f["span"], f["t"]) if f else (-1, 0, None); see = a <= P and Q <= b
    if see: tr += [(X(P), X(Q), yt - half, yb + half)] + [(X(P), X(Q), yr - half, yr + half)] * (T is not None)
    y = yr + hr + 12
    if cd:  # protein
        ya = y + 34 + (0 if let else H); label(ya + 4, "Protein", d.get("protein_id", ""), "one residue per codon"); c1 -= 3; near = range((cd[0][0] - c0) // 3, min(len(m.prot) - 1, (cd[-1][1] - c0 + 2) // 3))
        full = lambda j: all(at(c0 + 3 * j + i) is not None for i in range(3)); mid = lambda j: at(c0 + 3 * j + 1) + k / 2; parts = [(at(u), at(u) + (min(v, c1) - u) * k) for u, v in cd if u < c1]
        for u, v in () if let else parts: D.rect(u, y, v - u, ya - y, "#f3f3f3")
        if parts: D.line(parts[0][0], ya, parts[-1][1], ya, "#777", 1, "3 3")
        for u, v in parts: D.line(u, ya, v, ya, "#777", 1.3 if pt else 6)
        for j in filter(full, near if pt else ()):
            if let:
                for i, w in ((0, 0), (2, k)): D.line(at(c0 + 3 * j + i) + w, yr + 11, mid(j), ya - 9, "#777", .9, "1.5 2.5")
                D.text(mid(j), ya + 20, AA3.get(m.prot[j], "Xaa") + (str(j + 1) if "residue" in num else ""), 8.5)
                if "inter" in num and j + 1 in near and full(j + 1): D.text((mid(j) + mid(j + 1)) / 2, ya - 5, j + 1, 7, c="#555")
            D.bead(mid(j), ya, m.prot[j], 8 if let else min(5, 3 * r), "#e4e4e4" if let else "#bdbdbd", "#777", "#222")
        s3 = step(3 * k)
        if not let: rows(ya - 8, [(at(c0 + 3 * j), f"{j:,}", 0) for j in near if j % s3 == 0 and at(c0 + 3 * j) is not None], [(mid(j), f"p.{j+1}", j == 0) for j in near if (j == 0 or (j + 1) % s3 == 0) and at(c0 + 3 * j + 1) is not None])
        if see and T is not None and c0 <= T < c1 and full((T - c0) // 3): u = mid((T - c0) // 3); h, v = (9, 10) if let else (max(1.5 * k, 1.5), 6); tr.append((u - h, u + h, ya - v, ya + v))
        y = ya + (26 if let else 12)
    if nxt:
        l, q = X(nxt[0]), X(nxt[1]); l, q = min(l, (l + q) / 2 - 3), max(q, (l + q) / 2 + 3); x2 = fit(*nxt, L, width)[1]; x3 = 2 * L + width - x2; y += 4
        D.add(f'<rect x="{l:.1f}" y="{top:.1f}" width="{q-l:.1f}" height="{y-top:.1f}" fill="{NAVY}" fill-opacity=".07" stroke="{NAVY}" stroke-width="1.8"/>', True)
        D.poly([(l, y), (q, y), (x3, y + 40), (x2, y + 40)], "#e3ebf5"); D.line(x2, y + 40, x3, y + 40, NAVY, 1.8); y += 46
    return y

def render(m, scale="ladder", focus=None, flank=6, pitch=16, title=None, build37=False, rna="T", num=("inter", "residue"), wins=(), width=1240):
    d = m.d; D = Draw(); f = parse_focus(m, focus) if focus else None; L = 215; ident = lambda x: x
    full = scale != "residue"; zoom = scale == "zoom"; blocks = zoom or scale == "gene"; tr = []  # tr: (xl, xr, ytop, ybot) of the traced residue per track
    if blocks: W0 = width
    else:
        g = 46 if pitch > 12 else 36; items = gene_items(m, windows(m, f, flank, scale), full); lay = Lay(items, L, pitch, g); W0 = max(lay.x1 - L, 560)
        rl = rna_items(m, items); lr = Lay(rl, 0, pitch, g) if rl else None
        if lay.x1 - L < W0: lay = Lay(items, L + (W0 - lay.x1 + L) / 2, pitch, g)
        if lr: lr = Lay(rl, L + (W0 - lr.x1) / 2, pitch, g)
    R = L + W0; W = R + 60; P, Q = (f["p"], f["p"] + f["span"]) if f else (0, 0)
    gname = d.get("gene", "gene"); arrow = "reverse (−)" if m.minus else "forward (+)"
    def label(y, a, *b):
        D.text(L - 50, y, a, 12, "end", b=True)
        for j, t in enumerate(b): D.text(L - 50, y + 13 * (j + 1), t, 10, "end", c="#555")
    note = " ".join(t for k, t in (("inter", "Inter-residue numbers sit between residues and start at 0."), ("residue", "Residue numbers sit over residues and start at 1 (HGVS)." if scale == "gene" else "Residue numbers sit over residues, on grey, and start at 1 (HGVS).")) if k in num)
    D.text(24, 34, title or f"{gname}: genome to {'protein' if m.cds else 'RNA'}", 20, "start", b=True)
    D.text(24, 54, f"{gname} is transcribed from the {arrow} strand of {d.get('accession','the chromosome')}.", 11.5, "start", c="#444"); D.text(24, 70, note, 11.5, "start", c="#444")
    y = 92 if num else 78
    if zoom or not blocks:  # key: colours and base pairs
        for j, (a, b) in enumerate((("A", "T"), ("C", "G"))):
            kx = R - 106 + 62 * j; D.bead(kx, 30, a); D.line(kx + 9, 30, kx + 23, 30, dash="1.5 2.5"); D.bead(kx + 32, 30, b)
        D.text(R - 120, 34, "pairs", 10.5, "end", c="#444")
    if f:
        rows = describe(m, f); D.rect(24, y, 640, 17 * len(rows) + 28, "#fff8f7", RED)
        D.text(36, y + 18, "Traced position: " + f["name"], 12, "start", c=RED, b=True)
        for j, (a, b, c) in enumerate(rows):
            yy = y + 36 + 17 * j; D.text(36, yy, a, 11, "start", c="#555"); D.text(130, yy, b if "residue" in num or "inter" not in num else b.rsplit(":", 1)[0], 11.5, "start", b=True)
            if "inter" in num or c[0] != "[": D.text(420, yy, "inter-residue " + c if c[0] == "[" else c, 11, "start", c="#555")
        y += 17 * len(rows) + 52
    S = lambda p: L + W0 * p / m.n; M = (lambda x: L + R - x) if m.minus else ident  # locus to scale, chromosome orientation
    def locus(y, X, name, *sub):
        label(y + 4, name, *sub); D.line(L, y, R, y, w=1.5); right = (X(R) > X(L))
        for i in range(1, 40):
            x = L + W0 * i / 40; p = 3 if right else -3; D.add(f'<path d="M{x-p:.1f} {y-3} L{x:.1f} {y} L{x-p:.1f} {y+3}" fill="none" stroke="#777"/>')
        for i, ((a, b), t0) in enumerate(zip(m.exons, m.tx0)):
            l, r = sorted((X(S(a)), X(S(b)))); D.rect(l, y - 6, r - l, 12, PUR, "#000")
            if m.cds:
                c0, c1 = max(m.cds[0], t0), min(m.cds[1], t0 + b - a)
                if c0 < c1: l2, r2 = sorted((X(S(a + c0 - t0)), X(S(a + c1 - t0)))); D.rect(l2, y - 11, r2 - l2, 22, PUR, "#000")
            if len(m.exons) <= 12 or r - l > 12: D.text((l + r) / 2, y - 16, f"exon {i+1}" if len(m.exons) < 9 else i + 1, 9)
        if f: a, b = sorted((X(S(P)), X(S(Q)))); tr.append((a, b, y - 13, y + 13))
    if full:  # chromosome bar
        if d.get("chrom_length"):
            y += 14; label(y + 8, d.get("chrom", "Chromosome"), f"{d['chrom_length']:,} bp")
            D.rect(L, y, W0, 5, "#000"); D.rect(L, y + 10, W0, 5, "#000")
            for yy, a, b in ((y + 5, "5'", "3'"), (y + 17, "3'", "5'")): D.text(L - 8, yy, a, 10, "end"); D.text(R + 8, yy, b, 10, "start")
            gx = L + W0 * (d["start"] + m.n / 2) / d["chrom_length"]; s = -1 if m.minus else 1; ay = y + 24 if m.minus else y - 9
            D.line(gx, y - 6, gx, y + 21, "#7b3f8c", 2.5); D.line(gx, ay, gx + 26 * s, ay, "#7b3f8c", 1.5)
            D.add(f'<path d="M{gx+26*s:.1f} {ay-4} l{9*s} 4 l{-9*s} 4z" fill="#fff" stroke="#7b3f8c"/>'); D.text(gx + 40 * s, ay + 4, gname, 12, "end" if m.minus else "start", c="#7b3f8c", b=True, i=True)
            if f: tr.append((gx, gx, y - 6, y + 21))
            D.poly([(gx, y + 28), (gx + .5, y + 28), (R, y + 78), (L, y + 78)], "#f1eaf3"); y += 104
        else: y += 24
        if not zoom: locus(y, M, f"{gname} locus, to scale", f"{m.n:,} bp, chromosome direction"); y += 18
        for j, (k, o, nm) in () if zoom else enumerate((("inter", 0, "inter-residue"), ("residue", 1, "residue"))):
            if k in num: yy = y + 6 + 11 * (j if len(num) > 1 else 0); D.text(L, yy, f"{nm} {d['start']+o:,}", 9, "start"); D.text(R, yy, f"{d['start']+m.n:,}", 9, "end")
        y += 14
    def flip(y, h, a, b):
        D.rect(a, y, b - a, h, GREY); cx = (a + b) / 2 - 190
        D.add(f'<circle cx="{cx:.1f}" cy="{y+h/2:.1f}" r="8" fill="none" stroke="#000" stroke-width="1.8" stroke-dasharray="19 6"/>')
        D.text(cx + 16, y + h / 2 + 4, "reverse complement: read the other strand, so left and right swap", 11, "start", c="#333")
    if zoom:
        tr.clear(); T = tiers(m, f, wins); y -= 26 if d.get("chrom_length") else 0
        for i, (a, b) in enumerate(T): y = panel(D, m, a, b, y, L, W0, num, rna, f, f"View {i+1} of {len(T)}" if len(T) > 1 else "Whole gene", T[i + 1] if i + 1 < len(T) else None, label, tr)
    elif blocks:
        if m.minus: flip(y + 14, 24, L, R); y += 84; locus(y, ident, f"{gname}, gene direction", "5' to 3'"); y += 8
        k = W0 / m.txlen * (.62 if m.n > m.txlen * 1.3 else 1); x0 = L + (W0 - m.txlen * k) / 2; T = lambda t: x0 + t * k; ry = y + 84
        for (a, b), t0 in zip(m.exons, m.tx0): D.poly([(S(a), y + 5), (S(b), y + 5), (T(t0 + b - a), ry - 11), (T(t0), ry - 11)], "#f1eaf3")
        label(ry + 4, "RNA, to scale", f"{d.get('transcript','')}", f"{m.txlen:,} nt")
        for (a, b), t0 in zip(m.exons, m.tx0): D.rect(T(t0), ry - 6, (b - a) * k, 12, PUR, "#000", .8)
        if m.cds:
            for (a, b), t0 in zip(m.exons, m.tx0):
                c0, c1 = max(m.cds[0], t0), min(m.cds[1], t0 + b - a)
                if c0 < c1: D.rect(T(c0), ry - 11, (c1 - c0) * k, 22, PUR, "#000", .8)
            for t, nm, a in ((m.cds[0], "start", "end"), (m.cds[1], "stop", "start")): D.text(T(t) + (-4 if a == "end" else 4), ry + 24, nm + (f" {t:,}" if "inter" in num else f" {t + (nm == 'start'):,}" if num else ""), 9.5, a)
        if f and f["t"] is not None: tr.append((T(f["t"]), T(f["t"] + f["span"]), ry - 13, ry + 13))
        y = ry + 16
        if m.cds:
            py = ry + 78; a, b = T(m.cds[0]), T(m.cds[1] - 3); D.poly([(a, ry + 11), (b, ry + 11), (b, py - 8), (a, py - 8)], "#f4f4f4")
            label(py + 4, "Protein, to scale", d.get("protein_id", ""), f"{len(m.prot)-1:,} aa"); D.rect(a, py - 8, b - a, 16, "#d9d9d9", "#666")
            step = next(s for s in (10, 25, 50, 100, 250, 500, 1000, 5000) if len(m.prot) / s <= 9)
            res = "inter" not in num
            for v in range(0, len(m.prot), step) if num else ():
                v = max(v, 1) if res else v; xv = a + 3 * (v - .5 * res) * k; D.line(xv, py + 8, xv, py + 12, "#666"); D.text(xv, py + 22, v, 9)
            if f and f["t"] is not None and m.cds[0] <= f["t"] < m.cds[1] - 3:
                q = (f["t"] - m.cds[0]) // 3; tr.append((a + 3 * q * k, a + 3 * (q + 1) * k, py - 10, py + 10))
            y = py + 26
    else:
        X = (lambda x: lay.x0 + lay.x1 - x) if m.minus else ident; ga, gb = lay.x0, lay.x1
        if full:
            for kd, s, e, l, r in lay.items:
                if kd == "w":
                    p1, p2 = sorted((M(S(s)), M(S(e)))); q1, q2 = sorted((X(l), X(r))); D.poly([(p1, y + 10), (p2, y + 10), (q2, y + 60), (q1, y + 60)], "#ececec")
        y += 60 if full else 0
        if build37 and not d.get("alt"): sys.exit("this model has no GRCh37 placement")
        for a in ([d["alt"]] if build37 else []) + [None]:
            st = a["start"] if a else d["start"]; gv = lambda p, st=st: m.g(p, st); yt = y + 10 + head(lay, gv, num); yb = yt + 32
            label(yt + 4, f"DNA, {a['label'] if a else d.get('assembly','genome')}", a["accession"] if a else d.get("accession", ""), *([f"add {d['start']-st:,} for {d.get('assembly','')}"] if a else []))
            D.rect(ga, (yb if m.minus else yt) - 10, gb - ga, 20, PUR)
            for i in range(m.n) if m.n < 5000 else (i for k, s, e, *_ in lay.items if k == "w" for i in range(s, e)):
                if lay.shown(i): x = X(lay.x(i) + pitch / 2); D.line(x, yt, x, yb, *(("#000", 1, "1.5 2.5") if pitch > 12 else ("#888", .6)))
            fw, rv = (lambda i: m.seq[i]), (lambda i: m.seq[i].translate(COMP)); plus, mi = (rv, fw) if m.minus else (fw, rv)
            strand(D, lay, yt, plus, X, True); strand(D, lay, yb, mi, X, False); gaps(D, lay, yt - 9, yb + 9, X, lab_elided(m), 0); numbers(D, lay, yt, gv, X, num)
            if f: u, v = sorted((X(lay.x(P)), X(lay.x(Q)))); tr.append((u, v, yt - 10, yb + 10))
            y = yb + 12
            if a:
                for x in (ga, gb): D.line(x, y, x, y + 24, dash="2 3")
                D.text((ga + gb) / 2, y + 18, "same residues, different coordinates", 10.5, c="#444", i=True); y += 26
        if m.minus: flip(y + 2, 24, L, R); y += 30
        rg = d.get("refseqgene"); off = rg["start"] if rg else 0; nv = lambda p: p + off; yg = y + 14 + head(lay, nv, num)
        label(yg + 4, f"DNA, {gname} direction", *([rg["accession"]] if rg else [f"0 = first base of {d.get('transcript','transcript')}"]), "exons boxed")
        for a, b in m.exons:
            if not any(k == "g" and s <= a and b <= e for k, s, e, *_ in lay.items) and b > lay.items[0][1] and a < lay.items[-1][2]: D.exon(lay.x(a), lay.x(b), yg, a >= lay.items[0][1], b <= lay.items[-1][2])
        strand(D, lay, yg, lambda i: m.seq[i], ident, True); gaps(D, lay, yg - 9, yg + 9, ident, lab_elided(m), 1); numbers(D, lay, yg, nv, ident, num)
        if f: tr.append((lay.x(P), lay.x(Q), yg - 10, yg + 10))
        y = yg + 12
        if lr:
            hr = head(lr, ident, num, True); yr = y + 66 + hr; yh = yr - hr
            label(yr + 4, "RNA, spliced", d.get("transcript", ""), "letters as in RefSeq (T for U)" if rna == "T" else "")
            for i, ((a, b), t0) in enumerate(zip(m.exons, m.tx0)):
                if any(k == "g" and s <= a and b <= e for k, s, e, *_ in lay.items) or b <= lay.items[0][1] or a >= lay.items[-1][2]: continue
                l, r = lr.x(t0), lr.x(t0 + b - a); D.exon(l, r, yr, a >= lay.items[0][1], b <= lay.items[-1][2])
                for u, v, ok in ((lay.x(a), l, a >= lay.items[0][1]), (lay.x(b), r, b <= lay.items[-1][2])):
                    if ok: D.line(u, yg + 10, v, yh, dash="2 3"); D.line(v, yh, v, yr - 10, "#999", 1, "2 3")
                xm = (lay.x(a) + lay.x(b) + l + r) / 4; D.text(xm + 40 * bool(f and scale == "residue"), (yg + yh) / 2 + 8, f"exon {i+1}", 11, i=True)
            if m.cds:
                for t, nm in ((m.cds[0], "start"), (m.cds[1] - 3, "stop")):
                    if lr.shown(t): D.rect(lr.x(t) + 1.5 * (pitch - 16), yr + 10, 48, 16, "#d6d6d6"); D.text(lr.x(t) + 1.5 * pitch, yr + 22, nm, 10, b=True)
            strand(D, lr, yr, lambda i: m.rna[i].replace("T", rna), ident, True); gaps(D, lr, yr - 9, yr + 9, ident, lambda s, e: [f"{e-s:,} nt"], 4); numbers(D, lr, yr, ident, ident, num, ("c." if m.cds else "n.", m.cname))
            if f and f["t"] is not None: tr.append((lr.x(f["t"]), lr.x(f["t"] + f["span"]), yh if "residue" in num else yr - 10, yr + 10))
            y = yr + 30
            cod = [k for k in range(len(m.prot) - 1) if all(lr.shown(m.cds[0] + 3 * k + j) for j in range(3))] if m.cds else []
            if cod:
                ya = yr + 82; cx = lambda k: lr.x(m.cds[0] + 3 * k) + 1.5 * pitch; label(ya + 4, "Protein", d.get("protein_id", ""), "one residue per codon")
                D.line(cx(cod[0]), ya, cx(cod[-1]), ya, w=1.3)
                for u, v in zip(cod, cod[1:]):
                    xm = (cx(u) + cx(v)) / 2
                    if v == u + 1:
                        if "inter" in num and (pitch > 12 or v % 5 == 0): D.text(xm, ya - 5 - 3 * (pitch < 12), v, 7, c="#555")
                    else: D.rect(cx(u) + 12, ya - 8, cx(v) - cx(u) - 24, 16, "url(#gap)"); D.text(xm, ya + 3, f"{v-u-1:,} aa", 8)
                for k in cod:
                    for q in (0, 3): D.line(cx(k) + (q - 1.5) * pitch, yr + 11, cx(k), ya - 9, "#777", .9, "1.5 2.5")
                    D.bead(cx(k), ya, m.prot[k], 8 if pitch > 12 else 5, "#e4e4e4", "#777", "#222")
                    if pitch > 12 or (k + 1) % 5 == 0: D.text(cx(k), ya + 20, AA3.get(m.prot[k], "Xaa") + (str(k + 1) if "residue" in num else ""), 8.5)
                if f and f["t"] is not None and (f["t"] - m.cds[0]) // 3 in cod: k = (f["t"] - m.cds[0]) // 3; tr.append((cx(k) - 9, cx(k) + 9, ya - 10, ya + 10))
                y = ya + 30
    for (a, b, c, e), nxt in zip(tr, tr[1:] + [None]):  # the traced position, last so it stays on top
        if b - a < 3: a, b = (a + b) / 2 - 1.5, (a + b) / 2 + 1.5
        D.add(f'<rect x="{a:.1f}" y="{c:.1f}" width="{b-a:.1f}" height="{e-c:.1f}" rx="2" fill="none" stroke="{RED}" stroke-width="2.2"/>', True)
        if nxt: D.line((a + b) / 2, e, (nxt[0] + nxt[1]) / 2, nxt[2] - 2, RED + "99", 1.5, top=True)
    H = y + 34; defs = '<defs><linearGradient id="gap"><stop offset="0" stop-color="#e2e2e2"/><stop offset=".5" stop-color="#b8b8b8"/><stop offset="1" stop-color="#e2e2e2"/></linearGradient></defs>'
    return f'<svg xmlns="http://www.w3.org/2000/svg" width="{W:.0f}" height="{H:.0f}" viewBox="0 0 {W:.0f} {H:.0f}" font-family="Liberation Sans, Arial, Helvetica, sans-serif">{defs}<rect width="100%" height="100%" fill="#fff"/>' + "\n".join(D.o + D.top) + "</svg>"

# ---- NCBI
def eut(tool, **q):
    time.sleep(.4)  # NCBI allows 3 requests a second without a key
    for i in range(4):
        try:
            with urllib.request.urlopen(EUT + tool + ".fcgi?" + urllib.parse.urlencode(q), timeout=120) as r: return r.read().decode()
        except OSError as e:
            if i == 3: sys.exit(f"NCBI request failed ({tool} {q.get('id', q.get('term', ''))}): {e}")
            time.sleep(2 ** i)
def fasta(acc, a=None, b=None):
    q = dict(db="nuccore", id=acc, rettype="fasta", retmode="text")
    if a is not None: q.update(seq_start=max(1, a + 1), seq_stop=b)
    return "".join(l.strip() for l in eut("efetch", **q).splitlines() if not l.startswith(">")).upper()
def features(txt):
    out = []
    for l in txt.splitlines():
        c = l.split("\t")
        if len(c) >= 2 and re.match(r"[<>]?\d", c[0]):
            iv = tuple(int(v.strip("<>^")) for v in c[:2])
            if len(c) > 2 and c[2]: out.append((c[2], [iv], {}))
            elif out: out[-1][1].append(iv)
        elif len(c) >= 5 and out: out[-1][2].setdefault(c[3], c[4])
    return out

def fetch(nm):
    ids = json.loads(eut("esearch", db="gene", term=f"{nm}[nucleotide accession]", retmode="json"))["esearchresult"]["idlist"]
    if not ids: sys.exit(f"NCBI Gene has no record for {nm}; check the accession and version")
    G = json.loads(eut("esummary", db="gene", id=ids[0], retmode="json"))["result"][ids[0]]
    gi = next((g for g in G["genomicinfo"] if g["chraccver"].startswith("NC_")), None) or sys.exit("no chromosome placement")
    nc = gi["chraccver"]; lo, hi = sorted((gi["chrstart"], gi["chrstop"])); hi += 1
    fs = features(eut("efetch", db="nuccore", id=nc, seq_start=lo + 1, seq_stop=hi, rettype="ft", retmode="text")); have = set(); ex = None
    for k, iv, q in fs:
        r = re.search(r"[NX][MR]_\d+\.\d+", q.get("transcript_id", ""))
        if r and k != "CDS":
            have.add(r[0])
            if r[0] == nm: ex = iv
    if not ex: sys.exit(f"{nm} is not in the current annotation of {nc}. Annotated: {', '.join(sorted(have))}")
    minus = ex[0][0] > ex[0][1]; iv = [(lo + min(a, b) - 1, lo + max(a, b)) for a, b in ex]; s, e = min(a for a, _ in iv), max(b for _, b in iv)
    raw = fasta(nc, s, e); seq = revcomp(raw) if minus else raw
    exons = sorted((e - b, e - a) if minus else (a - s, b - s) for a, b in iv)
    d = dict(gene=G["name"], strand="-" if minus else "+", chrom="Chromosome " + G["chromosome"], accession=nc, start=s, assembly="GRCh38" if G["organism"]["taxid"] == 9606 else "current assembly", transcript=nm, sequence=seq, exons=exons)
    doc = json.loads(eut("esummary", db="nuccore", id=nc, retmode="json"))["result"]; d["chrom_length"] = doc[doc["uids"][0]]["slen"]
    rec = fasta(nm); spl = "".join(seq[a:b] for a, b in exons); d["notes"] = []
    if len(rec) < len(spl) or set(rec[len(spl):]) - {"A"}: sys.exit(f"{nm} ({len(rec)} nt) and its genomic exons ({len(spl)} nt) align with gaps; this tool cannot draw that")
    mm = [i for i in range(len(spl)) if rec[i] != spl[i]]
    if len(mm) > .02 * len(spl): sys.exit(f"{len(mm)} transcript bases differ from the genome; the two do not align cleanly")
    if mm: d["notes"].append(f"{len(mm)} transcript bases differ from the genome (first at n.{mm[0]+1}); the genome's bases are drawn")
    c = next((x for x in features(eut("efetch", db="nuccore", id=nm, rettype="ft", retmode="text")) if x[0] == "CDS"), None)
    if c:
        if len(c[1]) > 1: sys.exit("CDS with a ribosomal slip is not supported")
        d["cds"] = [c[1][0][0] - 1, c[1][0][1]]; r = re.search(r"[NXY]P_\d+\.\d+", c[2].get("protein_id", "")); d["protein_id"] = r[0] if r else ""
        if r and not mm: d["protein"] = "".join(l for l in eut("efetch", db="protein", id=r[0], rettype="fasta", retmode="text").splitlines() if l[:1] != ">")
    if d["assembly"] == "GRCh38":  # other placements are found by exact sequence match, never by arithmetic
        h = next((h for h in G.get("locationhist", []) if h["assemblyaccver"].startswith("GCF_000001405.25") and h["chraccver"].startswith("NC_")), None)
        if h:
            a = max(0, min(h["chrstart"], h["chrstop"]) - 5000); i = fasta(h["chraccver"], a, max(h["chrstart"], h["chrstop"]) + 5000).find(raw)
            if i >= 0: d["alt"] = dict(label="GRCh37", accession=h["chraccver"], start=a + i)
            else: d["notes"].append("GRCh37 sequence differs here, so no GRCh37 placement")
        ids = json.loads(eut("esearch", db="nuccore", term=f"{G['name']}[gene] AND RefSeqGene[keyword] AND human[orgn]", retmode="json"))["esearchresult"]["idlist"]; best = None
        if ids:
            D = json.loads(eut("esummary", db="nuccore", id=",".join(ids[:5]), retmode="json"))["result"]
            for u in sorted(D["uids"], key=lambda u: D[u]["slen"]):
                i = fasta(D[u]["accessionversion"]).find(seq)
                if i >= 0: best = dict(accession=D[u]["accessionversion"], start=i); break
        if best: d["refseqgene"] = best
        else: d["notes"].append("no RefSeqGene with identical sequence")
    return d

if __name__ == "__main__":
    A = argparse.ArgumentParser(description=__doc__); sub = A.add_subparsers(dest="cmd", required=True)
    a = sub.add_parser("fetch"); a.add_argument("accession"); a.add_argument("-o", required=True)
    a = sub.add_parser("draw"); a.add_argument("model"); a.add_argument("-o", required=True); a.add_argument("--scale", choices=["gene", "zoom", "ladder", "residue"], default="ladder")
    a.add_argument("--detail", choices=["letters", "dots"], default="letters"); a.add_argument("--window", action="append", default=[]); a.add_argument("--width", type=int, default=1240)
    a.add_argument("--focus"); a.add_argument("--flank", type=int); a.add_argument("--title"); a.add_argument("--build37", action="store_true"); a.add_argument("--rna", choices=["T", "U"], default="T")
    a.add_argument("--numbering", choices=["both", "inter-residue", "residue", "none"], default="both")
    a = A.parse_args()
    if a.cmd == "fetch":
        d = fetch(a.accession); m = Model(d); json.dump(d, open(a.o, "w"), indent=1)
        print(f"{d['gene']} {d['transcript']} strand {d['strand']} {d['accession']}:[{d['start']}, {d['start']+m.n}) {len(m.exons)} exons, {m.txlen} nt, {max(0,len(m.prot)-1)} aa"); [print("note:", n) for n in d["notes"]]
    else:
        m = Model(json.load(open(a.model))); dots = a.detail == "dots"
        if a.window and a.scale != "zoom": sys.exit("--window needs --scale zoom")
        svg = render(m, a.scale, a.focus, (8 if dots else 6) if a.flank is None else a.flank, 7 if dots else 16, wins=[parse_window(m, w) for w in a.window], width=max(600, a.width), title=a.title, build37=a.build37, rna=a.rna, num={"both": ("inter", "residue"), "inter-residue": ("inter",), "residue": ("residue",), "none": ()}[a.numbering]); open(a.o, "w").write(svg); print("wrote", a.o)
        if a.focus: [print(*r, sep="\t") for r in describe(m, parse_focus(m, a.focus))]
```
