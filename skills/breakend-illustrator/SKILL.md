---
name: "breakend-illustrator"
description: "Use to illustrate breakends and the junctions they form (translocations, fusions, inversions, deletions, duplications), with positions, kept sides, linkers and VRS or VCF notation."
---

# Breakend illustrator

Draws breakends and the junctions they form, as an SVG. Bases come from NCBI, and the pairs, numbers, junction sequence and shared bases are computed. Do not draw or edit them by hand, because a plausible wrong base is hard to spot.

A breakend is an inter-residue position plus the side that is kept, always stated on the forward strand of the reference:

- `end=N` keeps everything to the left of N. Other ways to write it: (N, <) or (?, N).
- `start=N` keeps everything to the right of N. Other ways to write it: (N, >) or (N, ?).

This is how VRS 2.0 states a breakend, as a SequenceLocation with only `end` or only `start`.

## Set up

The renderer is the only `python` block at the end of this file. Extract it, do not retype it. Put this skill's base directory in place of SKILL_DIR:

```bash
python3 -c 'import re,sys; t=open(sys.argv[1]).read(); open("breakends.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")' SKILL_DIR/SKILL.md
```

It needs Python 3 and no packages. `fetch` needs network access to eutils.ncbi.nlm.nih.gov.

## Use

```bash
python3 breakends.py fetch --a NC_000022.11:end=23310394 --b NC_000009.12:start=130841783 -o m.json
python3 breakends.py fetch --hgvs NC_000002.11:g.38121110_47669522inv -o m.json
python3 breakends.py draw m.json -o m.svg
python3 breakends.py draw m.json --detail dots --zoom 12 -o m_zoom.svg
```

`--hgvs` takes exact `inv`, `del` and `dup` ranges. An inversion gives two junctions, drawn one above the other. `--linker ACGT` adds bases found between the two pieces. Give only `--a` for a single break, and draw it with `--view cut`.

| Draw option | Effect |
|---|---|
| `--view junction` (default) | Whole sequences as bars, the bases around each break, and the joined result |
| `--view cut` | One break seen from both strands, each with its own numbers, and the two breakends it makes |
| `--numbering both` (default), `inter-residue`, `residue`, `none` | Turns each numbering system on or off |
| `--detail letters` (default), `dots` | Lettered circles, or small coloured dots with position markers spaced further apart. Use dots to show more sequence or when a drawing is too wide |
| `--zoom N` | With dots in the junction view, frames N bases on each side of the junction and enlarges them with letters below. N is 4 to 30 |
| `--flank N` | Bases on each side of a break: 4 to 60 with letters (default 12), 4 to 150 with dots (default 30). Fewer bases give bigger dots |
| `--title` | Replaces the title |

## Convert positions first

Most mistakes here are off by one or on the wrong side, so convert before you fetch:

- A kept piece whose last base is residue N, running left: `end=N`.
- A kept piece whose first base is residue N, running right: `start=N-1`.
- VCF breakends, with the record at POS s and the mate at p. The base at s is kept.

| ALT | `--a` | `--b` |
|---|---|---|
| `t[p[` | `end=s` | `start=p-1` |
| `t]p]` | `end=s` | `end=p` |
| `]p]t` | `start=s-1` | `end=p` |
| `[p[t` | `start=s-1` | `start=p-1` |

The linker reads from `--a` to `--b`. For the last two rows, inserted bases in the ALT must be reverse complemented first.

- A fusion named only by genes or cytogenetic bands has no exact position. Ask for it or find a source. Do not guess.

## Reading the drawing

- A is blue, C red, G green, T yellow, in circles and in dots. A always pairs with T and C with G.
- Purple is the first piece and green the second. Faded bases are not in the junction.
- A piece marked "reverse complement" has numbers that run down from left to right.
- A dashed red box marks shared bases (microhomology). The break can sit anywhere in it and give the same sequence, so the VRS location is a range.
- A blue frame marks the window that is enlarged below it.
- `start` joined to `end` is the same junction as `end` joined to `start` read from the other strand. The drawing puts the `end` piece first.

## Check before you share

- If a sequenced junction exists, such as a GenBank record, confirm that the drawn junction or its reverse complement occurs in it.
- Compare the printed VCF line with the source.
- Render the SVG to an image and look at it. Deliver the SVG, plus a PNG at 4x size, which keeps small dots smooth.

## The VRS output

`draw` prints each junction in the shape of a VRS 2.0 Adjacency. It is for reading, not for computing identifiers:

- `refgetAccession` is missing, because it needs the digest of the whole reference sequence.
- VRS 2.0 has not published its algorithm for shared bases. The range covers every equivalent position.
- VRS says the first location must use `end`. When both pieces are `start`, no order can meet that rule, so the order given is kept.
- The order by accession and coordinate that VRS asks for is not applied.

## Sequences that are not in NCBI

Write the JSON by hand. Each part is a start position and the bases from there.

```json
{"sequences": {"S": {"label": "Sequence S", "length": 20, "parts": [[0, "TACAATACCCGGGTATACCC"]]}},
 "junctions": [{"a": {"sequence": "S", "end": 8}, "b": {"sequence": "S", "start": 14}, "linker": ""}]}
```

## Not covered

Uncertain breakpoints, copy number, circular sequences, and whole derivative chromosomes built from several junctions. Say so rather than adapting a drawing. To follow a position from genome to protein, use sequence-alignment-illustrator if it is available.

## Renderer

```python
#!/usr/bin/env python3
"""Draw breakends and the junctions they form as SVG. Standard library only.
A breakend is an inter-residue position on a forward reference strand plus the side that is kept:
end=N keeps everything left of N, start=N keeps everything right of N (as in a VRS SequenceLocation)."""
import argparse, json, re, sys, time, urllib.parse, urllib.request

COMP = str.maketrans("ACGTN", "TGCAN"); rc = lambda s: s.translate(COMP)[::-1]
FILL = dict(A="#b2d6ef", C="#ffbbb1", G="#c7e8ac", T="#ffeca9", N="#eeeeee")
LINE = dict(A="#0c7cba", C="#c92d39", G="#7ab648", T="#fcc438", N="#888888")
INK = dict(A="#07547f", C="#8f1420", G="#3f6b1f", T="#7a5800", N="#444444")
RED, GREY, NAVY = "#c92d39", "#e9e9e9", "#1d4f91"
P = 16                                                         # width of one residue: 16 for lettered circles, 3 to 8 for dots
PIECE = (("#d9c6dc", "#6a3d78"), ("#bfe0da", "#17695d"))      # fill and ink of the first and second piece
REACH = 150                                                    # bases fetched on each side of a break

# ---------------------------------------------------------------- model
class Ref:
    def __init__(s, name, d):
        s.name, s.label, s.n = name, d.get("label", name), d["length"]; s.parts = [(a, q.upper().replace("U", "T")) for a, q in d["parts"]]
        for a, q in s.parts:
            if set(q) - set("ACGTN"): sys.exit(f"{name}: sequence may hold only A, C, G, T and N")
            if a < 0 or a + len(q) > s.n: sys.exit(f"{name}: sequence runs past its length of {s.n}")
    def base(s, i):
        for a, q in s.parts:
            if a <= i < a + len(q): return q[i - a]
    def get(s, a, b): return "".join(s.base(i) or "N" for i in range(a, b))

class End:
    """One breakend."""
    def __init__(s, refs, d):
        if d["sequence"] not in refs: sys.exit(f"no sequence named {d['sequence']}")
        s.ref = refs[d["sequence"]]; s.left = "end" in d
        if s.left == ("start" in d): sys.exit("give each breakend exactly one of start or end")
        s.pos = d["end"] if s.left else d["start"]
        if not (0 < s.pos <= s.ref.n if s.left else 0 <= s.pos < s.ref.n): sys.exit(f"{s.ref.name}: position {s.pos} keeps no sequence on that side")
    def into(s, i):                                # i-th base back from the break, reading towards it, on the strand being read
        return s.ref.base(s.pos - 1 - i) if s.left else comp1(s.ref.base(s.pos + i))
    def out(s, i):                                 # i-th base after the break, reading away from it into the kept side
        return comp1(s.ref.base(s.pos - 1 - i)) if s.left else s.ref.base(s.pos + i)
    def lost(s, i, first):                         # i-th base on the far side, in the reading direction of the piece
        b = s.ref.base(s.pos + i) if s.left else s.ref.base(s.pos - 1 - i)
        return b if first == s.left else comp1(b)
    def avail(s): return s.pos if s.left else s.ref.n - s.pos
    key = property(lambda s: "end" if s.left else "start")
    note = property(lambda s: f"({s.pos:,}, <)  or  (?, {s.pos:,})" if s.left else f"({s.pos:,}, >)  or  ({s.pos:,}, ?)")
    residue = property(lambda s: s.pos if s.left else s.pos + 1)
comp1 = lambda b: b and b.translate(COMP)

class Junction:
    """Read left to right: first piece into the break, linker, second piece out of it."""
    def __init__(s, refs, d):
        a, b = End(refs, d["a"]), End(refs, d["b"]); s.linker = d.get("linker", "").upper()
        if set(s.linker) - set("ACGTN"): sys.exit("linker may hold only A, C, G, T and N")
        s.swapped = not a.left and b.left          # start+end is the same junction as end+start read from the other strand
        if s.swapped: a, b, s.linker = b, a, rc(s.linker)
        s.a, s.b = a, b
        if a.ref is b.ref and a.left and not b.left and a.pos == b.pos and not s.linker: sys.exit("these two breakends rejoin the reference unchanged")
        s.l = s.r = 0
        if not s.linker:                           # bases shared by both sides: the break can slide over them
            eq = lambda x, y: x is not None and x == y and x != "N"
            while s.r < min(REACH, b.avail()) and eq(a.lost(s.r, True), b.out(s.r)): s.r += 1
            while s.l < min(REACH, a.avail()) and eq(a.into(s.l), b.lost(s.l, False)): s.l += 1
    def span(s, e, first):                         # range of equivalent positions
        up, down = (s.r, s.l) if first == e.left else (s.l, s.r)
        return [e.pos - down, e.pos + up]
    def kind(s):
        a, b = s.a, s.b
        if a.ref is not b.ref: k = "joins two different sequences"
        elif a.left and not b.left: k = f"looks like a deletion of {b.pos-a.pos:,} bases" if b.pos > a.pos else f"looks like a tandem duplication of {a.pos-b.pos:,} bases" if a.pos > b.pos else "looks like an insertion"
        else: k = "is one side of an inversion-type rearrangement"
        return f"This junction {k}." + (" The second piece is reverse complemented." if a.left and b.left else " The first piece is reverse complemented." if not a.left else "")
    def vrs(s):
        """VRS 2.0 shape. refgetAccession needs the digest of the full reference sequence, so it is not filled in."""
        amb = s.l + s.r > 0
        loc = lambda e, first: {"type": "SequenceLocation", "sequenceReference": {"type": "SequenceReference", "id": e.ref.name}, e.key: s.span(e, first) if amb else e.pos}
        v = {"type": "Adjacency", "adjoinedSequences": [loc(s.a, True), loc(s.b, False)]}
        if s.linker: v["linker"] = {"type": "LiteralSequenceExpression", "sequence": s.linker}
        if amb: v["homology"] = True
        return v
    def vcf(s):
        a, b = s.a, s.b; br = "]" if b.left else "["; mate = f"{br}{b.ref.name}:{b.residue}{br}"; t = a.ref.base(a.residue - 1)
        return f"{a.ref.name}  POS {a.residue}  REF {t}  ALT " + (t + s.linker + mate if a.left else mate + rc(s.linker) + t)

# ---------------------------------------------------------------- drawing
class Draw:
    def __init__(s): s.o = []
    def add(s, t): s.o.append(t)
    def line(s, x1, y1, x2, y2, c="#000", w=1, dash="", op=1): s.add(f'<line x1="{x1:.1f}" y1="{y1:.1f}" x2="{x2:.1f}" y2="{y2:.1f}" stroke="{c}" stroke-width="{w}" opacity="{op}"' + (f' stroke-dasharray="{dash}"' if dash else "") + "/>")
    def rect(s, x, y, w, h, f="none", c="none", sw=1, dash=""): s.add(f'<rect x="{x:.1f}" y="{y:.1f}" width="{w:.1f}" height="{h:.1f}" fill="{f}" stroke="{c}" stroke-width="{sw}"' + (f' stroke-dasharray="{dash}"' if dash else "") + "/>")
    def poly(s, pts, f, op=1): s.add('<polygon points="' + " ".join(f"{x:.1f},{y:.1f}" for x, y in pts) + f'" fill="{f}" opacity="{op}"/>')
    def text(s, x, y, t, size=11, a="middle", c="#000", b=False, i=False, rot=0):
        t = str(t).replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
        s.add(f'<text x="{x:.1f}" y="{y:.1f}" font-size="{size}" text-anchor="{a}" fill="{c}"' + (' font-weight="bold"' if b else "") + (' font-style="italic"' if i else "") + (f' transform="rotate({rot} {x:.1f} {y:.1f})"' if rot else "") + f">{t}</text>")
    def bead(s, x, y, ch, op=1):
        if P < 12: return s.add(f'<circle class="dot" cx="{x:.2f}" cy="{y:.1f}" r="{P*.42:.3g}" fill="{LINE[ch]}" opacity="{op}"/>')
        s.add(f'<g class="base" opacity="{op}"><circle cx="{x:.1f}" cy="{y:.1f}" r="6.6" fill="{FILL[ch]}" stroke="{LINE[ch]}" stroke-width="1.6"/>'); s.text(x, y + 3.1, ch, 8.6, b=True, c=INK[ch]); s.add("</g>")
    def tip(s, x, y, five): s.add(f'<circle cx="{x:.1f}" cy="{y:.1f}" r="4" fill="{"black" if five else "white"}" stroke="#000" stroke-width="1.5"/>')
    def gem(s, x, y): s.add(f'<path d="M{x:.1f} {y-6:.1f} l6 6 l-6 6 l-6 -6z" fill="#fff" stroke="{RED}" stroke-width="1.4"/>')

def ends(D, x0, x1, y, left5, more=(True, True)):
    for x, s, five, m in ((x0, -1, left5, more[0]), (x1, 1, not left5, more[1])):
        D.line(x, y, x + 14 * s, y, w=1.3, dash="2 2" if m else ""); D.tip(x + 18 * s, y, five); D.text(x + 28 * s, y + 4, "5'" if five else "3'", 11, "end" if s < 0 else "start", b=True)

def beads(D, x0, y, seq, op=lambda i: 1):
    if P < 12: D.line(x0, y, x0 + len(seq) * P, y, "#fff", P)
    for i in range(len(seq)):
        if op(i) == 1 and P > 12: D.line(x0 + i * P, y, x0 + (i + 1) * P, y, w=1.5)
        D.bead(x0 + (i + .5) * P, y, seq[i], op(i))

def double(D, x0, y, seq, op=lambda i: 1):
    for i in range(len(seq)): D.line(x0 + (i + .5) * P, y, x0 + (i + .5) * P, y + 32, *(("#000", 1, "1.5 2.5") if P > 12 else ("#888", .6, "")), op(i))
    beads(D, x0, y, seq, op); beads(D, x0, y + 32, seq.translate(COMP), op)

tall = lambda big: 6 + 4.6 * len(f"{big:,}")
def head(big, num): return 12 + (tall(big) + 3 if "inter" in num else 0) + (tall(big) + 2 if "residue" in num else 0)
def numbers(D, x0, y, vals, num, big, full=(), ink="#555", nudge=None):
    """vals: the inter-residue number at each boundary, left to right. A residue's own number is the larger of its two boundaries."""
    y -= 12; t = tall(big)
    def row(yy, pts, keep, col):
        for i, (x, v) in enumerate(pts):
            near = any(0 < abs(i - k) * P < 20 for k in keep)
            if i in keep or (v % (10 if P > 12 else 20) == 0 and not near and (P > 12 or pts is bd or all(abs(x - x0 - k * P) > 8 for k in full))): D.text(x + 2.5 + (nudge or {}).get(i, 0) * (pts is bd), yy, f"{v:,}", 7.5, "start", rot=-90, b=True, c=RED if i in full and pts is bd else col if col != "#555" else "#000")
            elif P > 12: D.text(x, yy, v % 10, 6.5, c=col)
    bd = [(x0 + i * P, v) for i, v in enumerate(vals)]
    if "inter" in num: row(y, bd, set(full) or {0}, ink); y -= t + 3
    if "residue" in num: D.rect(x0, y - t - 2, P * (len(vals) - 1), t + 2, GREY); row(y - 3, [(x0 + (i + .5) * P, max(p, q)) for i, (p, q) in enumerate(zip(vals, vals[1:]))], {0}, ink)

def junction(D, J, y, num, w, W, head_txt, zoom=0):
    global P
    a, b = J.a, J.b; D.text(24, y + 14, head_txt, 14, "start", b=True); D.text(24, y + 32, J.kind(), 11.5, "start", c="#444"); y += 44
    cols = [(36, "Breakend"), (150, "Sequence"), (290, "Keeps")] + ([(420, "Inter-residue position")] if "inter" in num else []) + ([(640, "Kept residue at the break")] if "residue" in num else []) + [(830, "VRS location")]
    D.rect(24, y, W - 48, 64 + 17 * (1 + bool(J.linker)), "#fff8f7", RED)
    for x, t in cols: D.text(x, y + 17, t, 10.5, "start", c="#555")
    for k, e in enumerate((a, b)):
        yy = y + 35 + 17 * k; sp = J.span(e, k == 0); v = {"Breakend": ("first", "second")[k], "Sequence": e.ref.name, "Keeps": "left of the break" if e.left else "right of the break", "Inter-residue position": e.note, "Kept residue at the break": f"{e.residue:,}", "VRS location": f"{e.key}: " + (f"[{sp[0]}, {sp[1]}]" if sp[0] < sp[1] else str(e.pos))}
        for x, t in cols: D.text(x, yy, v[t], 11.5, "start", b=t == "Breakend", c=PIECE[k][1] if t == "Breakend" else "#000")
    if J.linker: D.text(36, y + 69, f"Linker: {J.linker if len(J.linker) <= 60 else str(len(J.linker)) + ' bases'}", 11.5, "start")
    D.text(36, y + 69 + 17 * bool(J.linker), "VCF breakend (residue numbers): " + J.vcf(), 11, "start", c="#444")
    y += 102 + 17 * bool(J.linker); xs = (70, W - 70 - 2 * w * P)
    big = max(a.pos, b.pos) + w; H = head(big, num); yt = y + 76 + H + 16; tops = []
    for k, e in enumerate((a, b)):
        x0, (pf, pi) = xs[k], PIECE[k]; lo, hi = max(0, e.pos - w), min(e.ref.n, e.pos + w); x0 += (w - (e.pos - lo)) * P; x1 = x0 + (hi - lo) * P; xb = x0 + (e.pos - lo) * P
        L, R = xs[k], xs[k] + 2 * w * P; bx = L + (R - L) * e.pos / e.ref.n                     # whole-sequence bar
        D.text(L, y - 3, e.ref.label, 12, "start", b=True); D.text(L, y + 10, f"{e.ref.name}, {e.ref.n:,} bases", 10, "start", c="#555")
        for l, r, keep in ((L, bx, e.left), (bx, R, not e.left)): D.rect(l, y + 16, max(r - l, .5), 12, pf if keep else "#fff", pi if keep else "#aaa", 1, "" if keep else "3 2")
        D.gem(bx, y + 22); D.poly([(bx, y + 31), (bx + .5, y + 31), (x1, y + 62), (x0, y + 62)], "#f0f0f0")
        kl, kr = (x0, xb) if e.left else (xb, x1); D.rect(kl, yt - 10, kr - kl, 52, pf); fade = lambda i, e=e, lo=lo: 1 if (lo + i < e.pos) == e.left else .28
        double(D, x0, yt, e.ref.get(lo, hi), fade); ends(D, x0, x1, yt, True, (lo > 0, hi < e.ref.n)); ends(D, x0, x1, yt + 32, False, (lo > 0, hi < e.ref.n))
        numbers(D, x0, yt, list(range(lo, hi + 1)), num, big, {e.pos - lo}, nudge={e.pos - lo: -6})
        D.line(xb, yt - H - 8, xb, yt + 52, RED, 1.4, "4 3"); D.gem(xb, yt - H - 12); D.gem(xb, yt + 56)
        D.text((kl + kr) / 2, yt + 58, "kept", 10.5, i=True, c=pi); side = 1 if e.left else -1
        D.text(xb + side * max(12 + 45, w * P / 2), yt + 58, "not in this junction", 10.5, i=True, c="#888")
        tops.append((kl, kr))
    y = joined(D, J, yt + 128 + H, num, w, W, "Junction", yt + 66, tops, zoom)
    if zoom:                                       # the framed bases again, large enough for letters
        old, P = P, 16; y = joined(D, J, y + 6 + head(big, num), num, zoom, W, "Zoomed in"); P = old
    return y

def joined(D, J, yj, num, w, W, name, yf=0, tops=(), zoom=0):
    """The junction itself, w bases on each side, first strand centred at yj. tops: x ranges at yf that feed into it."""
    a, b = J.a, J.b; H = head(max(a.pos, b.pos) + w, num)
    na, nb, nl = min(w, a.avail()), min(w, b.avail()), len(J.linker); show = J.linker if nl <= 24 else J.linker[:10] + J.linker[-10:]
    tot = (na + nb + len(show)) * P; x0 = (W - tot) / 2; xa, xl = x0 + na * P, x0 + (na + len(show)) * P; x1 = x0 + tot; big = max(a.pos, b.pos) + w; yy = yj + 72
    if zoom:
        zl, zr = xa - min(zoom, na) * P, xl + min(zoom, nb) * P; h = (min(zoom, na) + min(zoom, nb) + len(show)) * 8; yy = yj + 126
        D.poly([(zl, yj + 48), (zr, yj + 48), (W / 2 + h, yy), (W / 2 - h, yy)], "#e3ebf5"); D.line(W / 2 - h, yy, W / 2 + h, yy, NAVY, 1.8)
    for (p, q), k in (((x0, xa), 0), ((xl, x1), 1)): D.rect(p, yj - 10, q - p, 52, PIECE[k][0])
    for (l, r), (p, q), e, k in zip(tops, ((x0, xa), (xl, x1)), (a, b), (0, 1)):
        if (k == 0) != e.left: l, r = r, l         # reversed piece: its edges cross over on the way down
        D.poly([(l, yf), (r, yf), (q, yj - H - 6), (p, yj - H - 6)], PIECE[k][0], .45)
    seq = "".join(a.into(i) or "N" for i in range(na))[::-1] + show + "".join(b.out(i) or "N" for i in range(nb))
    if show: D.rect(xa, yj - 11, xl - xa, 54, "#fff", "#000", 1.3, "4 2"); D.text((xa + xl) / 2, yj - 16, "" if zoom else "linker", 10, i=True)
    double(D, x0, yj, seq); more = (a.avail() > na, b.avail() > nb); ends(D, x0, x1, yj, True, more); ends(D, x0, x1, yj + 32, False, more)
    if nl > 24: D.rect(xa + 10 * P - P / 2.3, yj - 9, P / 1.15, 50, "#b8b8b8"); D.text((xa + xl) / 2, yj + 56, f"{nl - 20} linker bases not shown", 9)
    sa, sb = (1 if a.left else -1), (-1 if b.left else 1); near = {} if show else {na: -5}
    numbers(D, x0, yj, [a.pos - sa * i for i in range(na, -1, -1)], num, big, {na}, PIECE[0][1], near); numbers(D, xl, yj, [b.pos + sb * i for i in range(nb + 1)], num, big, {0}, PIECE[1][1], {} if show else {0: 5})
    for x in {xa, xl}: D.line(x, yj - 10, x, yj + 46, RED, 1.6)
    if J.l + J.r:
        hl, hr = min(J.l, na), min(J.r, nb); D.rect(xa - hl * P, yj - 12, (hl + hr) * P, 56, "none", RED, 1.8, "3 2"); n = J.l + J.r
    if J.l + J.r and not zoom:
        D.text((x0 + x1) / 2, yy + 18, f"{'At least ' if REACH in (J.l, J.r) else ''}{n:,} shared base{'s' * (n > 1)} (microhomology): the break can sit at any point in the dashed box and give the same sequence.", 11, c=RED); yy += 18
    for (p, q), e, k in (((x0, xa), a, 0), ((xl, x1), b, 1)):
        cx = min((p + q) / 2, q - 68) if k == 0 else max((p + q) / 2, p + 68); D.text(cx, yj + 57, e.ref.label, 10.5, i=True, c=PIECE[k][1])
        if (k == 0) != e.left: D.text(cx, yj + 70, "reverse complement", 10.5, i=True, c=PIECE[k][1])
    if zoom: D.add(f'<rect x="{zl:.1f}" y="{yj-15:.1f}" width="{zr-zl:.1f}" height="63" fill="{NAVY}" fill-opacity=".07" stroke="{NAVY}" stroke-width="1.8"/>')
    D.text(24, yj + 4, name, 12, "start", b=True); D.text(24, yj + 18, "read 5' to 3'", 10, "start", c="#555")
    return yy + 28

def cut(D, e, y, num, w, W):
    """One break in one sequence, seen from both strands, as two breakends."""
    n, N = e.ref.n, e.pos; M = n - N; lo, hi = (0, n) if n * P <= 1440 else (max(0, N - w), min(n, N + w)); x0 = (W - (hi - lo) * P) / 2; x1 = x0 + (hi - lo) * P; xb = x0 + (N - lo) * P; xr = x0 + x1 - xb
    s = e.ref.get(lo, hi); big = n if n < 10 ** 6 else max(N, M) + w; H = head(big, num); more = (lo > 0, hi < n); yt = y + H + 46
    D.text(24, y + 14, f"{e.ref.label}: one break, two breakends", 14, "start", b=True)
    double(D, x0, yt, s); ends(D, x0, x1, yt, True, more); ends(D, x0, x1, yt + 32, False, more); numbers(D, x0, yt, list(range(lo, hi + 1)), num, big, {N - lo}, nudge={N - lo: -6})
    D.line(xb, yt - H - 6, xb, yt + 46, RED, 1.4, "4 3"); D.gem(xb, yt - H - 12); D.gem(xb, yt + 52); at = lambda p: f"{p:,}" if "inter" in num else f"between residues {p:,} and {p+1:,}" if num else ""; D.text(xb + 12, yt - H - 8, at(N), 12, "start", b=True)
    cy = yt + 76; ys = cy + 50 + H
    D.add(f'<path d="M{xb:.1f} {yt+58:.1f} L{xb:.1f} {cy+13:.1f} C{xb:.1f} {cy+36:.1f} {xr:.1f} {cy+16:.1f} {xr:.1f} {ys-H-2:.1f}" fill="none" stroke="{RED}" stroke-width="1.3" stroke-dasharray="2 3"/>')
    bw = max(x1 - x0, 400); D.rect((W - bw) / 2, cy - 12, bw, 24, GREY); D.text(W / 2, cy + 4, "reverse complement: the other strand read 5' to 3', with its own numbers", 11, c="#333")
    beads(D, x0, ys, rc(s)); ends(D, x0, x1, ys, True, more[::-1]); numbers(D, x0, ys, [n - p for p in range(hi, lo - 1, -1)], num, big, {hi - N}, nudge={hi - N: -6})
    D.line(xr, ys - H - 2, xr, ys + 190, RED, 1.4, "4 3"); D.gem(xr, ys + 196); D.text(xr + 12, ys + 200, f"{M:,}  =  {n:,} − {N:,}" if "inter" in num else at(M), 12, "start", b=True)
    for k, (yy, l, r, q) in enumerate(((ys + 48, xr, x1, rc(e.ref.get(lo, N))), (ys + 122, x0, xr, rc(e.ref.get(N, hi))))):
        D.rect(l, yy - 10, r - l, 20, PIECE[k][0]); beads(D, l, yy, q); d = "3'" if k == 0 else "5'"; o = "5'" if k == 0 else "3'"
        ob = "<" if k == 0 else ">"; own = f"({M:,}, >) or ({M:,}, ?)" if k == 0 else f"({M:,}, <) or (?, {M:,})"; fwd = f"({N:,}, {ob}) or " + (f"(?, {N:,})" if k == 0 else f"({N:,}, ?)")
        if "inter" in num: say = [f"reverse strand: at {M:,} in the {d} direction, {own}", f"forward strand: at {N:,} in the {o} direction, {fwd}"]
        elif num: say = [f"reverse strand: from residue {M + (k == 0):,} in the {d} direction", f"forward strand: from residue {N + (k == 1):,} in the {o} direction"]
        else: say = [f"reverse strand: the {d} side of the break", f"forward strand: the {o} side of the break"]
        t = [(f"Breakend {k+1}", 1), (say[0], 0), (say[1], 0), (f"VRS on {e.ref.name}: {'end' if k == 0 else 'start'} = {N}", 0)]
        side = "end" if k == 0 else "start"; tx = l - 10 if k == 0 else r + 10
        for j, (u, bold) in enumerate(t): D.text(tx, yy - 14 + 14 * j, u, 11, side, b=bool(bold), c=PIECE[k][1] if bold else "#333")
    return ys + 216

def render(m, view="junction", num=("inter", "residue"), w=12, title=None, dots=False, zoom=0):
    global P
    P = 16 if not dots else 8 if w <= 30 else 6 if w <= 60 else 4 if w <= 100 else 3
    refs = {k: Ref(k, v) for k, v in m["sequences"].items()}; D = Draw(); y = 88 if num else 72; B = []
    if view == "junction":
        if not all("b" in j for j in m["junctions"]): sys.exit("a junction needs two breakends; use --view cut for one")
        Js = [Junction(refs, j) for j in m["junctions"]]; W = max(1080, 140 + 4 * w * P + 150); auto = "Two breakends joined" if len(Js) == 1 else f"{len(Js)} junctions"
        for i, J in enumerate(Js): y = junction(D, J, y, num, w, W, m["junctions"][i].get("name") or (f"Junction {i+1} of {len(Js)}" if len(Js) > 1 else f"{J.a.ref.label} joined to {J.b.ref.label}"), zoom) + 18
    else:
        seen = []; W = 0; auto = "Breakends on one sequence"
        for j in m["junctions"]:
            for k in "ab":
                if k in j:
                    e = End(refs, j[k])
                    if (e.ref, e.pos) not in seen: seen.append((e.ref, e.pos)); B.append(e)
        for e in B: W = max(W, 1180, 140 + P * (e.ref.n if e.ref.n * P <= 1440 else 2 * w))
        for e in B:
            if not 0 < e.pos < e.ref.n: sys.exit("a cut needs sequence on both sides")
            y = cut(D, e, y, num, w, W) + 18
    note = " ".join(t for k, t in (("inter", "Inter-residue numbers sit between residues and start at 0."), ("residue", "Residue numbers sit over residues, on grey, and start at 1.")) if k in num)
    D.text(24, 34, title or m.get("title") or auto, 20, "start", b=True); D.text(24, 54, "Red marks a break. All positions are on the forward strand of the named sequence" + (" unless a line says otherwise." if view == "cut" else ". Faded bases are not in the junction."), 11.5, "start", c="#444"); D.text(24, 70, note, 11.5, "start", c="#444")
    for j, (a, b) in enumerate((("A", "T"), ("C", "G"))): kx = W - 146 + 62 * j; P = 16; D.bead(kx, 30, a); D.line(kx + 9, 30, kx + 23, 30, dash="1.5 2.5"); D.bead(kx + 32, 30, b)
    D.text(W - 160, 34, "pairs", 10.5, "end", c="#444")
    return f'<svg xmlns="http://www.w3.org/2000/svg" width="{W:.0f}" height="{y:.0f}" viewBox="0 0 {W:.0f} {y:.0f}" font-family="Liberation Sans, Arial, Helvetica, sans-serif"><rect width="100%" height="100%" fill="#fff"/>' + "\n".join(D.o) + "</svg>"

# ---------------------------------------------------------------- input
def eut(tool, **q):
    for i in range(5):
        time.sleep(.4 + i)                         # NCBI allows 3 requests a second without a key
        try:
            with urllib.request.urlopen(f"https://eutils.ncbi.nlm.nih.gov/entrez/eutils/{tool}.fcgi?" + urllib.parse.urlencode(q), timeout=60) as r: t = r.read().decode()
            if not t.startswith('{"error"'): return t
        except OSError as e: t = str(e)
    sys.exit(f"NCBI request failed for {q.get('id')}: {t[:200]}")

def parse_end(t):
    r = re.fullmatch(r"([^:\s]+):(start|end)=(\d+)", t.replace(",", ""))
    if not r: sys.exit(f"cannot read breakend {t}; use ACCESSION:end=N (keeps the left) or ACCESSION:start=N (keeps the right)")
    return {"sequence": r[1], r[2]: int(r[3])}

def parse_hgvs(t):
    r = re.fullmatch(r"([^:\s]+):[gm]\.(\d+)(?:_(\d+))?(inv|del|dup)", t)
    if not r: sys.exit(f"cannot read {t}; use ACCESSION:g.A_Binv, del or dup with exact positions")
    q, s, e = r[1], int(r[2]) - 1, int(r[3] or r[2]); mk = lambda k, p: {"sequence": q, k: p}
    if e <= s or (r[4] == "inv" and e - s < 2): sys.exit("the range must run from low to high")
    if r[4] == "del": return [dict(a=mk("end", s), b=mk("start", e))]
    if r[4] == "dup": return [dict(a=mk("end", e), b=mk("start", s))]
    return [dict(a=mk("end", s), b=mk("end", e)), dict(a=mk("start", s), b=mk("start", e))]

def fetch(js):
    pts = {}
    for j in js:
        for k in "ab":
            if k in j: pts.setdefault(j[k]["sequence"], set()).add(j[k].get("end", j[k].get("start")))
    out = {}
    for q, ps in pts.items():
        d = json.loads(eut("esummary", db="nuccore", id=q, retmode="json")).get("result", {}); u = (d.get("uids") or [None])[0]
        if not u or d[u].get("accessionversion") != q: sys.exit(f"NCBI has no nucleotide record {q}; give the accession with its version")
        n = d[u]["slen"]; c = re.search(r"chromosome (\w+), (GRCh\d+)", d[u]["title"]); parts = []
        for p in sorted(ps):
            if p > n: sys.exit(f"{q} is {n} bases long, so {p} is outside it")
            a, b = max(0, p - REACH), min(n, p + REACH)
            s = "".join(eut("efetch", db="nuccore", id=q, rettype="fasta", retmode="text", seq_start=a + 1, seq_stop=b).split("\n")[1:]).upper()
            if len(s) != b - a: sys.exit(f"NCBI returned {len(s)} bases for {q}, expected {b - a}")
            parts.append([a, s])
        out[q] = dict(label=f"Chromosome {c[1]} ({c[2]})" if c else q, length=n, parts=parts)
    return out

if __name__ == "__main__":
    A = argparse.ArgumentParser(description=__doc__); sub = A.add_subparsers(dest="cmd", required=True)
    a = sub.add_parser("fetch"); a.add_argument("--a"); a.add_argument("--b"); a.add_argument("--linker", default=""); a.add_argument("--hgvs"); a.add_argument("-o", required=True)
    a = sub.add_parser("draw"); a.add_argument("model"); a.add_argument("-o", required=True); a.add_argument("--view", choices=["junction", "cut"], default="junction"); a.add_argument("--flank", type=int); a.add_argument("--detail", choices=["letters", "dots"], default="letters"); a.add_argument("--zoom", type=int, default=0); a.add_argument("--title")
    a.add_argument("--numbering", choices=["both", "inter-residue", "residue", "none"], default="both")
    a = A.parse_args()
    if a.cmd == "fetch":
        if bool(a.hgvs) == bool(a.a): sys.exit("give either --hgvs, or --a with an optional --b")
        js = parse_hgvs(a.hgvs) if a.hgvs else [dict(a=parse_end(a.a), **({"b": parse_end(a.b)} if a.b else {}), linker=a.linker)]
        m = dict(title=a.hgvs, sequences=fetch(js), junctions=js); json.dump(m, open(a.o, "w"), indent=1); print("wrote", a.o)
    else:
        m = json.load(open(a.model)); num = {"both": ("inter", "residue"), "inter-residue": ("inter",), "residue": ("residue",), "none": ()}[a.numbering]
        dots = a.detail == "dots"; w = a.flank or (30 if dots else 12); top = REACH if dots else 60
        if not 4 <= w <= top: sys.exit(f"--flank must be 4 to {top} with --detail {a.detail}")
        if a.zoom and not (dots and a.view == "junction" and 4 <= a.zoom < w and a.zoom <= 30): sys.exit("--zoom needs --detail dots in the junction view, and must be 4 to 30 and below --flank")
        svg = render(m, a.view, num, w, a.title, dots, a.zoom); open(a.o, "w").write(svg); print("wrote", a.o)
        if a.view == "junction":
            refs = {k: Ref(k, v) for k, v in m["sequences"].items()}
            for j in m["junctions"]: J = Junction(refs, j); print(J.vcf()); print(json.dumps(J.vrs(), indent=1))
```
