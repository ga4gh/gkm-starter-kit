---
name: vrs-illustrator
description: Use to show the GA4GH VRS classes (SequenceLocation, Allele, Adjacency, copy number and others) behind a variant, drawn beside its sequence as class cards or in a compact notation, with computed identifiers.
---

# VRS illustrator

Draws VRS 2.1.1 objects below the sequence they describe, as SVG, in the views the user picks. The script computes bases, VOCA normalization and `ga4gh:` identifiers. Never edit those by hand.

SKILL_DIR is this skill's folder. The script needs Python 3.11 and eutils.ncbi.nlm.nih.gov.

```bash
python3 -c 'import re,sys; t=open(sys.argv[1]).read(); open("vrs.py","w").write(re.search(r"`{3}python\n(.*?)\n`{3}", t, re.S)[1]+"\n")' SKILL_DIR/SKILL.md
python3 vrs.py make NC_000001.11:236900418::AA -o m.json
python3 vrs.py draw m.json -o m.svg
```

| `make` input | Objects |
|---|---|
| SPDI, or HGVS g. m. n. c. p. | Allele. Add `--cis` to put several in a CisPhasedBlock |
| `c.20A>T --model gene.json` | Alleles on genome, transcript and protein; for an intronic change, a RelativeAllele. The model is from sequence-alignment-illustrator |
| `ACC:start=N,end=M` | SequenceLocation. `?..N` or `N..M` gives a Range |
| the same with `--copies 3` (or `'3..?'`), `--change gain` | CopyNumberCount, CopyNumberChange |
| `--join ACC:end=N ACC:start=M --linker ACG` | Adjacency. `end` keeps the left side, `start` the right |
| `file.json` | A breakend-illustrator model, or any VRS object, such as a DerivativeMolecule. A SequenceReference may give only `"id": "NC_..."` |

`draw` takes `--numbering both`, `inter-residue`, `residue` or `none`, `--title`, and `--objects` with one or more of these views, such as `--objects cards,short`:

| View | One Allele |
|---|---|
| `cards` (default) | Linked class cards with every field, like an ERD |
| `chips` | Nested coloured boxes, one tag per class |
| `labelled` | `VA(SL(NC_000001.11, 236900409, 236900418), RLE(11, 1))` |
| `short` | `VA NC_000001.11:236900409..236900418 > 11r1` |

`none` draws the sequence alone. If the user asks for a compact form without naming one, use `chips,short`. `labelled` and `short` are also printed, to paste elsewhere.

Short form: `start..end`, with a missing side left empty; `[a,b]` a Range, `?` open; `11r1` length and repeat unit; `100n` length only; `~` base to mapped; `1174R(-1..0)` anchor, side, offsets; `::` a join; `hom` homology; `|` a molecule end; `+( )` forward, `-( )` reverse complement; `x3` copies. Tags are VRS id prefixes, or initials where VRS has none (SR, SOL, LSE, RLE, LE, TB). Compact views leave out descriptive fields except homology, and sequences over 40 residues are cut with `...`.

The VRS JSON is in the model at `items[].vrs`.

Check the drawing before sharing it. Tell the user:

- Locations are inter-residue and on the forward strand of the named sequence. HGVS residue N is `start=N-1,end=N`.
- Draft classes may still change in VRS.
- VRS 2.1 takes the smallest repeat unit. vrs-python 2.3.3 takes the largest, so identifiers of some repeat insertions differ.
- Imported objects are not normalized.
- `baseState` and `mappedState` hold the new sequence, not the reference. On a reverse-strand gene they are reverse complements.

## Script

Names in it are shortened to fit the skill's size limit.

```python
#!/usr/bin/env python3
"""Draw GA4GH VRS 2.1.1 objects beside the sequence they describe, as SVG."""
import argparse,base64,hashlib,json,re,sys,time,urllib.parse,urllib.request
# refget digests of chromosomes 1 to 22, X and Y: accession version, then sha512t24u of the whole sequence
Ka,Kb,Kc,Kd,Ke,Kf,Kg,Kh,Ki,Kj,Kk,Kl,Km,Kn,Ko,Kp,Kq,Kr,Ks,Kt,Ku,Kv,Kw,Kx,Ky,Kz,K0,K1,K2,K3,K4,K5,K6,K7,K8,K9,Qa,Qb,Qc,Qd,Qe,Qf,Qg,Qh,Qi,Qj,Qk,Ql,Qm,Qn,Qo,Qp,Qq,Qr,Qs,Qt,Qu,Qv,Qw,Qx,Qy,Qz,Q0,Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8='adjoinedSequences|refgetAccession|SequenceLocation|SequenceReference|sequenceReference|location|sequence|homology|length|RelativeSequenceLocation|Allele|Adjacency|SequenceOffsetLocation|linker|baseState|mappedState|state|expressions|type|start|end|copies|offsetStart|offsetEnd|CisPhasedBlock|DerivativeMolecule|members|components|CopyNumberChange|copyChange|id|protein|nuccore|genomic|refget|repeatSubunitLength|LiteralSequenceExpression|transcript|accession|protein_id|left|right|RelativeAllele|relativeLocation|baseSequenceLocation|mappedSequenceLocation|anchor|anchorOrientation|#c92d39|#17695d|#6a3d78|TraversalBlock|none|m| font-weight="bold"|#fff|#222|inter|residue|#555|, forward strand on top|3 2|#444|#d9c6dc|CopyNumberCount|Terminus|reverse_complement|cards|vrs|written|inter-residue'.split("|")
bS="11Ya6Rs7DHhDeg7YaOSg1EoNi3U_nQ9SvO 12pnAqCRBrTsUoBghSD1yp_jXWSmlbdh4g 12Zu7h9AggXxhTaGVsy7h_EZSChSZGcmgX 12HxuclGHh0XCDuF8x6yQrpHUBL7ZntAHc 10aUiQCzCPZ2d0csHbMSbh2NzInhonSXwI 120iKlIQk2oZLoeOG9P1riRU6hvL5Ux8TV 14F-LrLMe1SRpfUZHkQmvkVKFEGaoDeHul 11209Z7zJ-mFypBEWLk4rNC6S_OxY5p7bs 12KEO-4XBcm1cxeo_DIQ8_ofqGUkp4iZhI 11ss8r_wB0-b9r44TQTMmVTI92884QvBiB 102NkFm8HK88MqeNkCgj78KidCAXgnsfV1 126wlJpONE3oNb4D69ULmEXhqyDZ4vwNfl 11_0wi-qoDrvram155UmcSC-zA5ZK4fpLT 9eK4D2MosgK_ivBkgi6FVPg5UXs1bYESm 10AsXvWL1-2i5U_buw6_niVIxD6zTbAuS6 10yC_0RBj3fgBlvgyAuycbzdubtLxq-rE0 11dLZ15tNO1Ur0IcGjwc3Sdi_0A6Yf4zm7 10vWwFhJ5lQDMhh-czg06YtlWqu0lvFAZV 10IIB53T8CNeJJdUqzn9V_JnRtQadwWCbl 11-A1QmD_MatoqxvgVxBLZTONHz9-c7nQo 95ZUqxCmDDgN4xTRbaSjN8LwgZironmB8 117B7SHsmchAR0dFcDCuSFjJAo7tX87krQ 11w0WZEvgJF0zf_P4yyTzjjv9oW1z61HHP 108_liLu1aycC0tPQPFmUaGXJLDs5SbPZ5"
bZ="10S_KjnFVz-FE7M0W6yoaUDgYxLPc1jyWU 119KdcA9ZpY1Cpvxvg8bMSLYDUpsX6GDLO 11VNBualIltAyi2AI_uXcKU7M9XUOuA7MS 11iy7Zfceb5_VGtTQzJ-v5JpPbpeifHD_V 9vbjOdMfHJvTjK_nqvFvpaSKhZillW0SX 11KqaUhJMW3CDjhoVtBetdEKT1n6hM-7Ek 13IW78mgV5Cqf6M24hy52hPjyyo5tCCd86 10tTm7wmhz0G4lpt8wPspcNkAD_qiminj6 11HBckYGQ4wYG9APHLpjoQ9UUe9v7NxExt 10-BOZ8Esn8J88qDwNiSEwUr5425UXdiGX 9XXi2_O1ly-CCOi3HP5TypAw7LtC6niFG 11105bBysLoDFQHhajooTAUyUkNiZ8LJEH 10Ewb9qlgTqN6e_XQiRVYpoUfZJHXeiUfH 85Ji6FGEKfejK1U6BMScqrdKJK8GqmIGf 9zIMZb3Ft7RdWa5XYq0PxIlezLY2ccCgt 9W6wLoIFOn4G7cjopxPxYNk2lcEqhLQFb 10AjWXsI7AkTK35XW9pgd3UbjpC3MAevlz 9BTj4BDaaHYoPhD3oY2GdwC_l0uqZ92UD 9ItRDD47aMoioDCNW_occY5fWKZBKlxCX 10iy_UbUrvECxFRX5LPTH_KPojdlT7BKsf 8LpTaNW-hwuY_yARP0rtarCnpCQLkgVCg 10XOgHwwR3Upfp5sZYk6ZKzvV25a4RBVu8 10v7noePfnNpK8ghYXEqZ9NukMXW7YeNsm 9BT7QyW5iXaX_1PSX-msSGYsqRdMKqkj-"
SQ={f"NC_{i:06d}.{re.match('[0-9]{1,2}', t[:len(t) - 32])[0]}":"SQ."+t[-32:]for g in(bS,bZ)for i,t in enumerate(g.split(),1)}
SQ["NC_012920.1"]="SQ.k3grVkjY-hoWcCUojHw6VU6GE3MZ8Sct"
F,K=sys.exit,isinstance;aA=str.maketrans("ACGTN","TGCAN");rc=lambda s:s.translate(aA)[::-1]
bU="FFLLSSSSYY**CC*WLLLLPPPPHHQQRRRRIIIMTTTTNNKKSSRRVVVVAAAADDEEGGGG"
bi={a+b+c:bU[16*i+4*j+k]for i,a in enumerate("TCAG")for j,b in enumerate("TCAG")for k,c in enumerate("TCAG")}
bn=dict(zip("ACDEFGHIKLMNPQRSTVWY*","Ala Cys Asp Glu Phe Gly His Ile Lys Leu Met Asn Pro Gln Arg Ser Thr Val Trp Tyr Ter".split()));bN={v:k for k,v in bn.items()}
a1,RG,SL,aR,SR,LO,an=Ka,Kb,Kc,Kd,Ke,Kf,Kg
# ---- VRS 2.1.1 classes: digest prefix, digest fields (! marks a required one), other fields
aC=dict(
Allele=("VA","location! state!",""),
RelativeAllele=("RA","relativeLocation! baseState! mappedState!",""),
CisPhasedBlock=("CPB","members!",Ke),
Adjacency=("AJ","adjoinedSequences! linker",Kh),
Terminus=("TM","location!",""),
DerivativeMolecule=("DM","components!","circular"),
CopyNumberCount=("CN","location! copies!",""),
CopyNumberChange=("CX","location! copyChange!",""),
SequenceLocation=("SL","sequenceReference start end",Kg),
RelativeSequenceLocation=("RSL","baseSequenceLocation! mappedSequenceLocation!",""),
SequenceOffsetLocation=("","sequenceReference! anchor! anchorOrientation! offsetStart offsetEnd",""),
SequenceReference=("","refgetAccession!","residueAlphabet moleculeType circular sequence"),
LiteralSequenceExpression=("","sequence!",""),
ReferenceLengthExpression=("","length! repeatSubunitLength!",Kg),
LengthExpression=("",Ki,""),
TraversalBlock=("","component orientation",""))
aX="RelativeAllele RelativeSequenceLocation SequenceOffsetLocation CopyNumberChange LengthExpression Terminus DerivativeMolecule TraversalBlock".split()
aQ="id type digest name description aliases extensions".split()
aj=["complete genomic loss","high-level loss","low-level loss","loss","regional base ploidy","gain","low-level gain","high-level gain"]
am=dict(location=Kc,state="LiteralSequenceExpression ReferenceLengthExpression LengthExpression",relativeLocation=Kj,members=Kk,adjoinedSequences="SequenceLocation RelativeSequenceLocation",
components="Allele CisPhasedBlock Terminus TraversalBlock",component=Kl,sequenceReference=Kd,baseSequenceLocation=Kc,mappedSequenceLocation=Km)
for k in(Kn,Ko,Kp):am[k]=am[Kq]
am["Terminus.location"]=am[Ka]
ag=lambda t,i:aC[t][i].replace("!","").split()+[Kr]*(i>1 and aC[t][0]not in("","SL","RSL"))
def cr(o,at="object"):
 if K(o,str):return
 t=o.get(Ks)
 if t not in aC:F(f"{at}: {t} is not a VRS 2.1.1 class")
 for k in o:
  if k not in aQ+ag(t,1)+ag(t,2):F(f"{at}: {t} has no field {k}")
 for k in re.findall(r"(\w+)!",aC[t][1]):
  if k not in o:F(f"{at}: {t} needs {k}")
 for k,v in o.items():
  ok=am.get(f"{t}.{k}",am.get(k))
  if ok:
   for i,c in enumerate(v if K(v,list)else[v]):
    if K(c,dict)and c.setdefault(Ks,ok)not in ok.split():F(f"{at}.{k}: {c[Ks]} is not allowed here")
    cr(c,f"{at}.{k}"+(f"[{i}]"if K(v,list)else ""))
  if k in(Kt,Ku,Kv,Ki,Kw,Kx)and not(K(v,int)or K(v,list)and len(v)==2 and all(x is None or K(x,int)for x in v)):F(f"{at}.{k} must be a whole number or a Range of two")
 if t==Kl:
  if len(o[Ka])!=2:F(f"{at}: an Adjacency joins exactly two sequences")
  if any(K(l,dict)and Kt in l and Ku in l for l in o[Ka]):F(f"{at}: an adjoined sequence gives start or end, not both")
 if t in(Ky,Kz)and len(o.get(K0,o.get(K1)))<2:F(f"{at}: {t} needs at least two parts")
 if t==K2 and o[K3]not in aj:F(f"{at}: copyChange must be one of {', '.join(aj)}")
 if t==Kd and not re.fullmatch(r"SQ\.[\w-]{32}",o[Kb]):F(f"{at}: refgetAccession must be SQ. and 32 characters")
 # ---- computed identifiers
bt=lambda b:base64.urlsafe_b64encode(hashlib.sha512(b).digest()[:24]).decode()
def cc(o):
 if K(o,list):return[cc(x)for x in o]
 if K(o,str)and o.startswith("ga4gh:"):return o.split(".",1)[1]
 if not K(o,dict):return o
 sub=lambda v:digest(v)if K(v,dict)and aC[v[Ks]][0]else cc(v)
 d={k:[sub(x)for x in o[k]]if K(o.get(k),list)else sub(o.get(k))for k in[Ks]+ag(o[Ks],1)}  # an absent field counts as null, as in the official validation file
 if o[Ks]==Ky:d[K0]=sorted(d[K0])
 return d
aG=lambda o:json.dumps(cc(o),sort_keys=True,separators=(",",":"),ensure_ascii=False)
digest=lambda o:bt(aG(o).encode())
aO=lambda o:f"ga4gh:{aC[o[Ks]][0]}.{digest(o)}"
# ---- sequences from NCBI
def eut(bL,**q):
 for i in range(5):
  time.sleep(.4+i)
  try:
   with urllib.request.urlopen(f"https://eutils.ncbi.nlm.nih.gov/entrez/eutils/{bL}.fcgi?"+urllib.parse.urlencode(q),timeout=90)as r:t=r.read().decode()
   if not t.startswith('{"error"'):return t
  except OSError as e:t=str(e)
 F(f"NCBI request failed for {q.get(K4)}: {t[:200]}")
class bA:
 def __init__(s,d):s.d=d;s.id,s.n,s.aa=d[K4],d[Ki],d["alphabet"]=="aa";s.parts=d["parts"];s.label=d.get("label",s.id)
 def get(s,a,b,br=True):
  a,b=max(0,a),min(s.n,b)
  for p,q in s.parts:
   if p<=a and b<=p+len(q):return q[a-p:b-p]
  if a>=b:return ""
  if not br:return "".join(next((q[i-p]for p,q in s.parts if p<=i<p+len(q)),"N")for i in range(a,b))
  lo,hi=max(0,a-200),min(s.n,b+200);q=ci(s.id,s.aa,lo,hi);s.parts.append([lo,q]);return q[a-lo:b-lo]
def ci(Y,aa,lo=None,hi=None):
 q=dict(db=K5 if aa else K6,id=Y,rettype="fasta",retmode="text")
 if hi:q.update(seq_start=lo+1,seq_stop=hi)
 s="".join(eut("efetch",**q).split("\n")[1:]).upper().strip()
 if hi and len(s)!=hi-lo:F(f"NCBI returned {len(s)} residues for {Y}, expected {hi - lo}")
 return s
def cl(Y):return K5 if Y[:3]in("NP_","XP_","YP_")else "mRNA"if Y[:3]in("NM_","XM_")else "RNA"if Y[:3]in("NR_","XR_")else K7
class aZ:
 def __init__(s):s.by={}
 def __getitem__(s,Y):
  if Y in s.by:return s.by[Y]
  aa=cl(Y)==K5;d=json.loads(eut("esummary",db=K5 if aa else K6,id=Y,retmode="json")).get("result",{});u=(d.get("uids")or[None])[0]
  if not u or d[u].get("accessionversion")!=Y:F(f"NCBI has no record {Y}; give the version too")
  n=d[u]["slen"];parts=[];c=re.search(r"chromosome (\w+), (GRCh\d+)",d[u]["title"])
  if Y in SQ:r=SQ[Y]
  elif n<=3000000:q=ci(Y,aa);r="SQ."+bt(q.encode());parts=[[0,q]]
  else:F(f"{Y} is too long to compute its refgetAccession here")
  if parts and len(parts[0][1])!=n:F(f"NCBI returned a partial {Y}")
  s.by[Y]=bA(dict(id=Y,length=n,alphabet="aa"if aa else "na",refget=r,label=f"Chromosome {c[1]}, {c[2]}"if c else{K5:"Protein",K7:"Genomic sequence"}.get(cl(Y),"Transcript"),parts=parts));return s.by[Y]
 def b3(s,Y):
  q=s[Y];return{Ks:aR,K4:Y,RG:q.d[K8],"residueAlphabet":q.d["alphabet"],"moleculeType":cl(Y),**({"circular":True}if Y=="NC_012920.1"else{})}
 def of(s,b3):
  return next((q for q in s.by.values()if K(b3,dict)and q.d[K8]==b3[RG]),None)
  # ---- building objects
def loc(S,Y,start=None,end=None):return{Ks:SL,SR:S.b3(Y),**({}if start is None else{Kt:start}),**({}if end is None else{Ku:end})}
def rle(n,d,q):return{Ks:"ReferenceLengthExpression",Ki:n,K9:d,**({an:q}if n<=50 else{})}
bz=lambda q:{Ks:Qa,an:q}
def cn(q,s,e,ac):
 b3=q.get(s,e)
 if b3==ac:return s,e,rle(e-s,e-s,b3)
 while b3 and ac and b3[-1]==ac[-1]:b3,ac,e=b3[:-1],ac[:-1],e-1
 while b3 and ac and b3[0]==ac[0]:b3,ac,s=b3[1:],ac[1:],s+1
 if b3 and ac:return s,e,bz(ac)
 aI=b3 or ac;l,r,c=s,e,aI
 while l>0 and q.get(l-1,l)==c[-1]:l-=1;c=c[-1]+c[:-1]
 c=aI
 while r<q.n and q.get(r,r+1)==c[0]:r+=1;c=c[1:]+c[0]
 af=q.get(l,s)+ac+q.get(e,r)
 if b3:return l,r,rle(len(af),len(aI),af)
 for d in range(1,len(aI)+1):  # the smallest repeat unit, as VRS 2.1 asks (2.0 took the largest)
  if len(aI)%d==0 and d<=r-l and all(af[i]==af[i-d]for i in range(d,len(af))):return l,r,rle(len(af),d,af)
 return l,r,bz(af)
def parse(S,t,cds=None):
 r=re.fullmatch(r"([^:\s]+):(\d+):(\w*):(\w*)",t)
 if r:
  a,s,d,ac=r[1],int(r[2]),r[3],r[4];e=s+(int(d)if d.isdigit()else len(d))
  if d and not d.isdigit()and S[a].get(s,e)!=d.upper():F(f"{a} has {S[a].get(s, e)} at {s}, not {d}")
  return a,s,e,ac.upper(),"spdi"
 r=re.fullmatch(r"([^:\s]+):([cgmnp])\.\(?(.+?)\)?",t)
 if not r:F(f"cannot read {t}; use SPDI or HGVS")
 a,k,x=r[1],r[2],r[3];q=S[a];a0=f"hgvs.{k}"
 if k=="p":
  r=re.fullmatch(r"([A-Z][a-z]{2})(\d+)(?:_([A-Z][a-z]{2})(\d+))?(del|dup|delins|ins)?((?:[A-Z][a-z]{2}|\*)*|=)",x)
  if not r:F(f"p.{x} has no exact protein state")
  s,e=int(r[2])-1,int(r[4]or r[2]);ac="".join(bN.get(w,"*")for w in re.findall(r"[A-Z][a-z]{2}|\*",r[6]if r[6]!="="else ""));op=r[5]or("="if r[6]=="="else ">")
  for w,i in((r[1],s),(r[3],e-1)):
   if w and q.get(i,i+1)!=bN.get(w):F(f"{a} has {bn.get(q.get(i, i + 1), 'nothing')} at {i + 1}, not {w}")
 else:
  if k=="c"and cds is None:
   f=re.search(r"^<?(\d+)\t>?\d+\tCDS",eut("efetch",db=K6,id=a,rettype="ft",retmode="text"),re.M)
   if not f:F(f"{a} has no coding sequence")
   cds=[int(f[1])-1,None]
  if k=="c"and "*"in x and cds[1]is None:F("c.* positions need --model")
  P=r"(\*?-?\d+)";r=re.fullmatch(P+r"(?:_"+P+r")?(?:([ACGTN])>([ACGTN])|(delins|ins)([ACGTN]+)|(del|dup|inv)[ACGTN]*|(=))",x)
  if not r:F(f"cannot read {k}.{x}"+("; an intronic position needs --model"if re.search(r"\d[+-]\d",x)else ""))
  def at(v):
   if k!="c":return int(v)-1
   return cds[1]+int(v[1:])-1 if v[0]=="*"else cds[0]+int(v)-(int(v)>0)
  s=at(r[1]);e=(at(r[2])if r[2]else s)+1;op=">"if r[3]else r[5]or r[7]or "=";ac=r[4]or r[6]or ""
  if r[3]and q.get(s,e)!=r[3]:F(f"{a} has {q.get(s, e)} at that position, not {r[3]}")
 if not 0<=s<e<=q.n:F(f"{t} is outside {a}")
 if op=="ins":
  if e-s!=2:F("an insertion needs two neighbouring positions")
  s+=1;e=s
 if op=="dup":ac=q.get(s,e);s=e
 if op=="inv":ac=rc(q.get(s,e))
 if op=="=":ac=q.get(s,e)
 return a,s,e,ac,a0
def b5(S,a,s,e,ac,*a8):
 l,r,st=cn(S[a],s,e,ac)
 return{Ks:Kk,**({Kr:[{"syntax":x,"value":v}for x,v in a8]}if a8 else{}),LO:loc(S,a,l,r),Kq:st},dict(start=s,end=e,sequence=ac)
def levels(S,m,t):
 if ":"not in t:t=f"{m[Qb]}:{t}"
 n,minus,ex=len(m[an]),m["strand"]=="-",m["exons"];tx=m[Qb];name=t.split(":")[1];aq=[];add=lambda o,w:aq.append(dict(vrs=o,written=w))
 if t.split(":")[0]!=tx:F(f"this model is for {tx}")
 G=lambda g:m[Kt]+(n-g if minus else g)
 r=re.fullmatch(r"([cn])\.(\*?-?\d+)([+-]\d+)(?:_(\*?-?\d+)([+-]\d+))?(?:([ACGT])>([ACGT])|(delins|ins)([ACGT]+)|(del|dup)[ACGT]*)",name)
 cds=m.get("cds")or[0,0];aW=[sum(b-a for a,b in ex[:i])for i in range(len(ex))]
 if not r:
  a,s,e,ac,a0=parse(S,t,m.get("cds"));i=max(k for k,u in enumerate(aW)if u<=s)
  if e>aW[i]+ex[i][1]-ex[i][0]:F("the change crosses an exon boundary")
  g0,g1=sorted((G(ex[i][0]+s-aW[i]),G(ex[i][0]+e-aW[i])))
  o,w=b5(S,m[Qc],g0,g1,rc(ac)if minus else ac);add(o,w)
  o,w=b5(S,tx,s,e,ac,(a0,t));add(o,w)
  if m.get("cds")and e-s==len(ac)==1 and cds[0]<=s<cds[1]:
   j=(s-cds[0])//3;q=S[tx].get(cds[0]+3*j,cds[0]+3*j+3);f=(s-cds[0])%3;p=bi[q[:f]+ac+q[f+1:]];aE=bi[q]
   if j<S[m[Qd]].n and j:o,w=b5(S,m[Qd],j,j+1,p,("hgvs.p",f"{m[Qd]}:p.({bn[aE]}{j + 1}{'=' if p == aE else bn[p]})"));add(o,w)
  return aq
 def spot(v,bx):
  v=cds[1]+int(v[1:])-1 if v[0]=="*"else cds[0]+int(v)-(int(v)>0)if r[1]=="c"else int(v)-1;i=max(k for k,u in enumerate(aW)if u<=v);g=ex[i][0]+v-aW[i]
  if bx>0 and g!=ex[i][1]-1 or bx<0 and g!=ex[i][0]:F(f"{name}: count from the nearest end of an exon")
  return g+bx
 g=spot(r[2],int(r[3]));h=spot(r[4],int(r[5]))if r[4]else g;i=max((k for k,(a,b)in enumerate(ex)if b<=g),default=-1)
 if not 0<=i<len(ex)-1 or not ex[i][1]<=g<=h<ex[i+1][0]:F(f"{name} is not inside one intron")
 s,e=g,h+1;q=m[an];op=r[8]or r[10]or ">";ac=r[7]or r[9]or ""
 if r[6]and q[s]!=r[6]:F(f"the genome has {q[s]} there on the transcript strand, not {r[6]}")
 if op=="ins":s+=1;e=s
 if op=="dup":ac=q[s:e];s=e
 o,w=b5(S,m[Qc],*sorted((G(s),G(e))),rc(ac)if minus else ac);add(o,w);L,st=o[LO],o[Kq]
 aB=lambda c:n-(c-m[Kt])if minus else c-m[Kt];u,v=sorted((aB(L[Kt]),aB(L[Ku])));a,b=ex[i][1],ex[i+1][0]
 if not a<=u<=v<=b:F("the normalized change reaches an exon")
 b4=Qe if max(u-a,v-a)<=max(b-u,b-v)else Qf;z=a if b4==Qe else b
 ms={k:rc(x)if k==an and minus else x for k,x in st.items()}
 aq.append(dict(map=dict(minus=minus,left=G(a),right=G(b),exon=i+1),vrs={Ks:Qg,Kr:[{"syntax":f"hgvs.{r[1]}","value":f"{m[Qc]}({tx}):{name}"}],Qh:{Ks:Kj,Qi:L,
 Qj:{Ks:Km,SR:S.b3(tx),Qk:aW[i+1],Ql:b4,Kw:u-z,Kx:v-z}},Ko:st,Kp:ms}))
 return aq
def span(t):
 a,_,x=t.partition(":");d={}
 for p in x.replace("..","~").split(","):
  r=re.fullmatch(r"(start|end)=(\d+|\?~\d+|\d+~\?|\d+~\d+)",p)
  if not r:F(f"cannot read {t}; use ACC:start=N,end=M")
  d[r[1]]=int(r[2])if r[2].isdigit()else[None if v=="?"else int(v)for v in r[2].split("~")]
 return a,d
def cb(S,a,b,linker=""):
 E=[]
 for t in(a,b):
  Y,d=t if K(t,tuple)else span(t)
  if len(d)!=1 or not K(*d.values(),int):F("each side needs one exact start or end")
  (k,p),=d.items();E.append((Y,k==Ku,p))
  if not(0<p<=S[Y].n if k==Ku else 0<=p<S[Y].n):F(f"{Y}: {k}={p} keeps no sequence")
 linker=linker.upper();x,y=E;key=lambda e:(S[e[0]].d[K8],e[2])
 if x[1]<y[1]or x[1]==y[1]and key(x)>key(y):x,y,linker=y,x,rc(linker)  # the orientation VRS prefers
 if x[0]==y[0]and x[1]>y[1]and x[2]==y[2]and not linker:F("these ends rejoin the reference")
 def cf(e,i):p=e[2]+i if e[1]else e[2]-1-i;return S[e[0]].get(p,p+1)
 c=lambda e,b:b if e[1]else b.translate(aA)
 l=r=0
 if not linker:
  while cf(x,r)and cf(y,-1-r)and c(x,cf(x,r))==c(y,cf(y,-1-r)).translate(aA)!="N":r+=1
  while cf(x,-1-l)and cf(y,l)and c(x,cf(x,-1-l))==c(y,cf(y,l)).translate(aA)!="N":l+=1
 def L(e,bJ,up):p=[e[2]-bJ,e[2]+up];return loc(S,e[0],**{Ku if e[1]else Kt:p if l+r else e[2]})
 o={Ks:Kl,a1:[L(x,l,r)if x[1]else L(x,r,l),L(y,r,l)if y[1]else L(y,l,r)]}
 if linker:o[Kn]=bz(linker)
 if l+r:o[Kh]=True
 return dict(vrs=o)
 # ---- drawing
bG=dict(A="#b2d6ef",C="#ffbbb1",G="#c7e8ac",T="#ffeca9");bK=dict(A="#0c7cba",C=Qm,G="#7ab648",T="#fcc438");bX=dict(A="#07547f",C="#8f1420",G="#3f6b1f",T="#7a5800")
bF,ad,aD,ap,U,av="#e9e9e9","#5b3fa0","#b85c00",Qn,"#9c2f6b","#1d4f91";P=16
ar={c:("#555555","#f4f4f4")if c==aR else(ap,"#eef6f4")if "Location"in c else(U,"#fbf1f6")if "Expression"in c else(Qo,"#f5eff7")if c==Qp else(av,"#eff4fb")for c in aC}
bv=lambda v:"?"if v is None else f"{v:,}"
aF=lambda v:f"{bv(v[0])} to {bv(v[1])}"if K(v,list)else bv(v)
bQ=lambda t:t.replace("&","&amp;").replace("<","&lt;").replace(">","&gt;")
class bH:
 def __init__(s):s.o,s.top,s.w=[],[],0
 def add(s,t,top=False):(s.top if top else s.o).append(t)
 def b1(s,x1,y1,x2,y2,c="#000",w=1,au="",op=1,top=False):s.add(f'<line x1="{x1:.1f}" y1="{y1:.1f}" x2="{x2:.1f}" y2="{y2:.1f}" stroke="{c}" stroke-width="{w}" opacity="{op}"'+(f' stroke-dasharray="{au}"'if au else "")+"/>",top)
 def b0(s,x,y,w,h,f=Qq,c=Qq,sw=1,au="",r=0,op=1):s.w=max(s.w,x+w);s.add(f'<rect x="{x:.1f}" y="{y:.1f}" width="{w:.1f}" height="{h:.1f}" rx="{r}" fill="{f}" stroke="{c}" stroke-width="{sw}" fill-opacity="{op}"'+(f' stroke-dasharray="{au}"'if au else "")+"/>")
 def ce(s,bW,f,op=1):s.add('<polygon points="'+" ".join(f"{x:.1f},{y:.1f}"for x,y in bW)+f'" fill="{f}" opacity="{op}"/>')
 def text(s,x,y,t,a6=11,a=Kt,c="#000",b=False,i=False,bk=0,aK=False,top=False):
  z="middle"if a==Qr else a;t=str(t);u=len(t)*a6*(.6 if aK else.54);s.w=max(s.w,x if bk else x+(u if a==Kt else u/2 if a==Qr else 0));t=bQ(t)
  s.add(f'<text x="{x:.1f}" y="{y:.1f}" font-size="{a6}" text-anchor="{z}" fill="{c}"'+(Qs if b else "")+(' font-style="italic"'if i else "")+(' font-family="Menlo, monospace"'if aK else "")+(f' transform="rotate({bk} {x:.1f} {y:.1f})"'if bk else "")+f">{t}</text>",top)
 def bead(s,x,y,ch,op=1):
  s.add(f'<g class="base" opacity="{op}"><circle cx="{x:.1f}" cy="{y:.1f}" r="6.6" fill="{bG.get(ch, "#e4e4e4")}" stroke="{bK.get(ch, "#888")}" stroke-width="1.6"/>');s.text(x,y+3.1,ch,8.6,Qr,bX.get(ch,"#333"),True);s.add("</g>")
 def ca(s,k):s.o.insert(k,s.o.pop())
 def b2(s,x,y,n,c=ap):s.add(f'<circle cx="{x:.1f}" cy="{y:.1f}" r="7.5" fill="{c}"/>',True);s.text(x,y+3.6,n,10,Qr,Qt,True,top=1)
D=bH();b1,b0,ce,text,b2=D.b1,D.b0,D.ce,D.text,D.b2
def tip(x,y,d,c,w=7):ce([(x,y),(x-w*d,y-4),(x-w*d,y+4)],c)
def co(x,y,aM,Z,aa=False,op=lambda i:1):
 for yy,q in((y,aM),(y+30,aM.translate(aA)))[:1+Z]:
  for i,ch in enumerate(q):
   if op(i)==1:b1(x+i*P,yy,x+(i+1)*P,yy,w=1.5)
   if Z and yy==y:b1(x+(i+.5)*P,y+6,x+(i+.5)*P,y+24,w=1,au="1.5 2.5",op=op(i))
   if aa:D.add(f'<g class="aa"><circle cx="{x+(i+.5)*P:.1f}" cy="{yy:.1f}" r="7" fill="#e4e4e4" stroke="#777" stroke-width="1.4"/>');text(x+(i+.5)*P,yy+3.1,ch,8.6,Qr,Qu,True);D.add("</g>")
   else:D.bead(x+(i+.5)*P,yy,ch,op(i))
def cx(x0,x1,y,Z,aa=False,bI=(1,1),a5=0):
 for x,s in((x0,-1),(x1,1)):
  for k in range(1+Z):
   yy=y+30*k;b1(x,yy,x+9*s,yy,w=1.2,au="2 2"if bI[s>0]else "");text(x+13*s,yy+4,("N"if s<0 else "C")if aa else "5'"if(s<0)!=bool(k or a5)else "3'",10,Ku if s<0 else Kt,b=True)
def b6(x,y,n,aJ,Z,w=70):
 b0(x+2,y-9,w-4,18+30*Z,"#d9d9d9","#aaa");text(x+w/2,y+3.5+15*Z,f"{n:,} {aJ}",9,Qr)
class bj:
 def __init__(s,q,bT,fl,x0):
  sp=[]
  for a,b in sorted(bT):
   for l,r in[(a-fl,b+fl)]if b-a<=26 else[(a-fl,a+10),(b-10,b+fl)]:
    l,r=max(0,l),min(q.n,r)
    if sp and l<=sp[-1][1]+6:sp[-1][1]=max(r,sp[-1][1])
    else:sp.append([l,r])
  s.q,s.it,x=q,[],x0
  for i,(a,b)in enumerate(sp):
   if i:s.it.append((0,sp[i-1][1],a,x,x+70));x+=70
   s.it.append((1,a,b,x,x+(b-a)*P));x+=(b-a)*P
  s.x0,s.x1,s.lo,s.hi=x0,x,sp[0][0],sp[-1][1]
 def X(s,p):
  for w,a,b,x,y in sorted(s.it,reverse=True):
   if a<=p<=b:return x+(y-x)*(p-a)/(b-a or 1)
  return s.x0 if p<s.lo else s.x1
a7=lambda q:6+4.6*len(f"{q.n:,}")if q.n<10**6 else 58
def b9(q,ae):return 10+(a7(q)+3)*len(ae)
def cp(W,y,ae,be=()):
 y-=12;t=a7(W.q)
 for k in(Qv,Qw):
  if k not in ae:continue
  o=k==Qw
  if o:b0(W.x0,y-t-1,W.x1-W.x0,t+2,bF)
  for w,a,b,x,_ in W.it:
   for p in range(a,b+(not o))if w else():
    v,u=p+o,x+(p-a+.5*o)*P
    if any(p==z for z in be)and not o:continue
    if(v%10==0 or p==a)and not(p==a and v%10>8)and all(abs(u-W.X(z))>9 for z in be):text(u+2.5,y-2,f"{v:,}",7.5,bk=-90,b=True)
    else:text(u,y-2,v%10,6.5,Qr,Qx)
  y-=t+3
def cd(W,y,Z,op=lambda p:1):
 for w,a,b,x,_ in W.it:
  if w:co(x,y,W.q.get(a,b,False),Z,W.q.aa,lambda i,a=a:op(a+i))
  else:b6(x,y,b-a,"aa"if W.q.aa else "nt",Z)
 cx(W.x0,W.x1,y,Z,W.q.aa,(W.lo>0,W.hi<W.q.n))
def b8(x,y,q,bo=""):
 text(x,y,q.label if q.label!=q.id else q.id,12.5,b=True);text(x,y+14,f"{q.id}, {q.n:,} {'residues' if q.aa else 'bases'}{bo}",10,c=Qx)
 return y+24
Q=lambda v,hi:v if K(v,int)else next(x for x in(v[::-1]if hi else v)if x is not None)if any(x is not None for x in v)else None
def b7(S,y,As,ae):
 q=S.of(As[0][0][LO].get(SR)or As[0][3]);x0=60
 if not q:text(24,y+14,"No bases were available for this sequence.",11,c=Qx);return y+28
 As=sorted(((Q(a[LO][Kt],0),Q(a[LO][Ku],1),a,n,w)for a,n,w,_ in As),key=lambda t:t[:2]);Z=cl(q.id)==K7;aJ="aa"if q.aa else "nt"
 y=b8(24,y+14,q,Qy if Z else "");W=bj(q,[t[:2]for t in As],10,x0);lv,ba=[],[-1e9]*9
 for s,e,a,n,w in As:
  l=f"start {aF(a[Kf][Kt])}";r=f"end {aF(a[Kf][Ku])}";xl,xr=W.X(s)-14-6.2*len(l),W.X(e)+8+6.2*len(r);k=next(i for i,z in enumerate(ba)if z<xl);ba[k]=xr;lv.append((k,l,r))
  if xl<12:W=bj(q,[t[:2]for t in As],10,x0:=x0+14-xl)
 y+=18*(max(k for k,*_ in lv)+1);top=y;yr=y+b9(q,ae)+6;h=30*Z
 ca=len(D.o);cp(W,yr,ae,[p for t in As for p in t[:2]]);cd(W,yr,Z)
 for(s,e,a,n,w),(k,l,r)in zip(As,lv):
  xs,xe,yf=W.X(s),W.X(e),top-18*k-6;b0(xs,yr-10,xe-xs,20+h,ap,ap,1.6,op=.16);D.ca(ca)
  for x,c,k in((xs,ad,Kt),(xe,aD,Ku)):b1(x,yf-4,x,yr+11+h,c,1.8,"4 3"if K(a[LO][k],list)else "",top=1)
  text(xs-8,yf+3,l,11,Ku,ad,True);text(xe+8,yf+3,r,11,c=aD,b=True);b2((xs+xe)/2 if xe-xs>20 else xs-20-6.2*len(l),yf-1,n)
 y=yr+h+14
 for s,e,a,n,w in As:
  if w and(w[Kt],w[Ku])!=(s,e):
   xs,xe=W.X(w[Kt]),W.X(w[Ku]);y+=6;b1(xs,y,xe,y,"#777",2)
   for x in{xs,xe}:b1(x,y-5,x,y+5,"#777",2)
   for x,z in((min(xs,xe),W.X(s)),(max(xs,xe),W.X(e))):
    if abs(z-x)>8:d=1 if z>x else-1;b1(x+3*d,y,z-5*d,y,ap,1.4,Qz);tip(z,y,d,ap)
   t=f"insert {w[Kg]}"if w[Kt]==w[Ku]else f"delete {q.get(w[Kt], w[Ku], False) if w[Ku] - w[Kt] <= 20 else 'the range'}"if not w[an]else f"replace with {w[Kg]}"
   az=s<=w[Kt]and w[Ku]<=e;y+=18;text(W.x0,y,f"As written: {t if len(t) < 60 else t[:56] + '...'} at {w[Kt]:,}"+(f" to {w[Ku]:,}"if w[Ku]>w[Kt]else "")+"."+(" The change can be written anywhere in the green box, so the normalized location covers it all."if az else " Shared bases at the edges are trimmed."),10.5,c=Q0);y+=6
 if any(Kq not in a or K(a[LO][k],list)for*_,a,n,w in As for k in(Kt,Ku)):return y+14
 ya,x=y+38,W.x0;bV=sorted(As,key=lambda t:t[:2]);p=W.lo;bh=[]
 text(W.x0-20,ya-18,"With the allele state"+("s"if len(As)>1 else ""),10.5,c=Q0,i=True)
 def b3(a,b):
  nonlocal x
  for w,l,r,*_ in W.it:
   l,r=max(l,a),min(r,b)
   if l<r and w:co(x,ya,q.get(l,r,False),Z,q.aa);x+=(r-l)*P
   elif l<r:b6(x,ya,r-l,aJ,Z);x+=70
 for s,e,a,n,w in bV:
  b3(p,s);ca=len(D.o);st=a[Kq];xs=x;L=st.get(Ki);u=st.get(K9);t=st.get(an)
  if t is None and u is not None and K(L,int)and L<=2000:f=q.get(s,s+u,False);t=(f*(L//(u or 1)+1))[:L]
  if t is None:b6(x,ya,L if K(L,int)else 0,aJ,Z)if K(L,int)else text(x+4,ya+4,"length "+aF(L),9);x+=70
  elif len(t)<=40:co(x,ya,t,Z,q.aa);x+=len(t)*P
  else:co(x,ya,t[:12],Z,q.aa);b6(x+12*P,ya,len(t)-24,aJ,Z);x+=12*P+70;co(x,ya,t[-12:],Z,q.aa);x+=12*P
  if x==xs:x+=8
  b0(xs,ya-10,x-xs,20+h,U,U,1.8,op=.10);D.ca(ca);bh.append((W.X(s),W.X(e),xs,x));yy=ya+h+14
  if u and t and L>u and len(t)<=40:
   for i in range(0,L,u):r=min(L,i+u);b1(xs+i*P+2,yy,xs+r*P-2,yy,U,2,""if r-i==u else Qz)
   yy+=3
  if u is not None:text((xs+x)/2,yy+12,"length 0: nothing is left"if not L else f"length {L:,}, same as the reference"if L==u==e-s else f"length {L:,} from the reference, repeat unit {u:,}",10,Qr,U)
  elif t is not None and s<e and len(t)and len(As)==1:text((xs+x)/2,yy+12,"literal sequence",10,Qr,U)
  p=e
 b3(p,W.hi);cx(W.x0,x,ya,Z,q.aa,(W.lo>0,W.hi<q.n));yb=min(yr+h+14,ya-14)
 for a,b,c,d in bh:
  if y<yr+h+20:ce([(a,yb),(b,yb),(d,ya-12),(c,ya-12)],U,.12)
 return ya+h+40
def b4(l):return(Ku,True)if Ku in l else(Kt,False)
def cj(S,x,y,l,n,ae,aY,w=11):
 q=S.of(l.get(SR));k,left=b4(l);c=aD if left else ad;v=l[k];lo,hi=Q(v,0),Q(v,1)
 y=b8(x,y+14,q,Qy);W=bj(q,[(lo,hi)],w,x+24);yr=y+20+b9(q,ae);xl,xh=W.X(lo),W.X(hi);Z=cl(q.id)==K7;bE=hi if left else lo
 a,b=(W.x0,xh)if left else(xl,W.x1);b0(a,yr-11,b-a,22+30*Z,aY[0]);b0(xl,yr-12,xh-xl,24+30*Z,c,c,1.4,Qz,op=.12)if hi>lo else None;cp(W,yr,ae,[lo,hi]);cd(W,yr,Z,lambda p:1 if(p<bE)==left else.25)
 for u in{xl,xh}:b1(u,y+8,u,yr+12+30*Z,c,1.8,"4 3"if hi>lo else "",top=1)
 text(xh+8,y+10,f"{k} {aF(v)}",11,c=c,b=True);b2(xl-13,y+7,n);yb=yr+30*Z+24;text((a+b)/2,yb,"kept",10.5,Qr,aY[1],i=True)
 return yb+6,(a,b),W.x1+24
al=((Q1,Qo),("#bfe0da",Qn))
def cv(S,y,o,O,ae):
 L=o[a1]
 if not all(K(l,dict)and l[Ks]==SL and len({Kt,Ku}&set(l))==1 and S.of(l.get(SR))for l in L):text(24,y+14,"No bases were available for this junction.",11,c=Qx);return y+28
 y1,f0,xx=cj(S,24,y,L[0],O[id(L[0])],ae,al[0]);y2,f1,_=cj(S,xx+40,y,L[1],O[id(L[1])],ae,al[1]);y=max(y1,y2)
 n={Q(l[b4(l)[0]],1)-Q(l[b4(l)[0]],0)for l in L};k=max(n);bp=k>0 and not(len(n)==1 and o.get(Kh))
 if bp:text(24,y+16,"The exact break is not known, so no joined sequence is drawn.",10.5,c=Q0);return y+30
 aM=[]
 for i,l in enumerate(L):
  q=S.of(l[SR]);f,left=b4(l);p=Q(l[f],not left if i==0 else left);a,b=(p-12,p)if left else(p,p+12);b=min(q.n,b);s=q.get(max(0,a),b,False);aM.append(s if left==(i==0)else rc(s))
 lk=o.get(Kn);t=(lk or{}).get(an,"");m=lk and not t;tw=70 if m or len(t)>30 else len(t)*P;w0=len(aM[0])*P;x0=(f0[0]+f1[1])/2-(w0+tw+len(aM[1])*P)/2;yj=y+54;Z=cl(S.of(L[0][SR]).id)==K7;h=30*Z
 xs=(x0,x0+w0+tw);text(24,yj+4,"Junction",12,b=True);text(24,yj+18,"read 5' to 3'",10,c=Qx)
 for i,(l,f)in enumerate(zip(L,(f0,f1))):
  w=len(aM[i])*P;a,b=f if b4(l)[1]==(i==0)else f[::-1];ce([(a,y),(b,y),(xs[i]+w,yj-14),(xs[i],yj-14)],al[i][0],.4);b0(xs[i],yj-11,w,22+h,al[i][0]);co(xs[i],yj,aM[i],Z)
  if b4(l)[1]!=(i==0):text(xs[i]+w/2,yj+h+26,"reverse complement",10.5,Qr,al[i][1],i=True)
 if tw:
  if m or len(t)>30:L_=lk.get(Ki,len(t));b6(x0+w0,yj,L_ if K(L_,int)else 0,"nt",Z)
  else:co(x0+w0,yj,t,Z)
  b0(x0+w0,yj-12,tw,24+h,Qq,U,1.8,"4 2");text(x0+w0+tw/2,yj+h+26,Kn,10.5,Qr,U,i=True)
 if k:b0(xs[1],yj-12,min(k,12)*P,24+h,Qq,Qm,1.8,Qz);text(x0+w0+tw/2,yj+h+44,f"homology: {k} shared base{'s' * (k > 1)}, so each location is a Range",10.5,Qr,Qm)
 cx(x0,xs[1]+len(aM[1])*P,yj,Z);return yj+h+58
def copies(S,y,o,n):
 l=o[LO];q=S.of(l.get(SR))if K(l,dict)else None
 if q:y=b8(24,y+14,q)
 if q and Kt in l and Ku in l:
  a,b=Q(l[Kt],0),Q(l[Ku],1);x=lambda p:60+800*p/q.n;b0(60,y+4,800,9,Qu,r=4);b0(x(a),y,max(3,x(b)-x(a)),17,ap);ce([(x(a),y+18),(max(x(b),x(a)+3),y+18),(660,y+52),(260,y+52)],ap,.14);y+=52
  text(252,y+13,f"start {aF(l[Kt])}",11,Ku,ad,True);text(668,y+13,f"end {aF(l[Ku])}",11,c=aD,b=True);b2(460,y-8,n)
  for v,z,c in((l[Kt],260,ad),(l[Ku],660,aD)):b1(z,y,z,y+18,c,2,Qz if K(v,list)else "",top=1)
 b0(260,y+4,400,10,ap,op=.35);y+=32
 if o[Ks]==Q2:
  c=o[Kv];lo,hi=(c,c)if K(c,int)else(c[0]or 0,c[1]);text(252,y+9,f"copies {aF(c)}"if hi is not None else f"copies {lo} or more",11.5,Ku,av,True);m=lo if hi is None else hi
  for i in range(min(12,m)+(hi is None)):b0(260,y+15*i,400,10,av if i<lo else Qq,av,1,""if i<lo else "4 3",2)
  if m>12:text(668,y+9,f"12 of {m} drawn",10,c=Qx)
  return y+15*max(1,min(12,m)+(hi is None))+14
 text(24,y+9,"copyChange, relative to the baseline copy number",11,c=Q0);y+=18
 for i,v in enumerate(aj):on=v==o[K3];b0(24+142*(i%8),y,136,22,av if on else "#f1f1f1",av if on else "#ccc",r=4);text(92+142*(i%8),y+15,v,9.5,Qr,Qt if on else "#777",on)
 return y+40
def result(x0,x1,y,st,aL,aE,Z,a5=0):
 t=st.get(an);n=st.get(Ki)if t is None else len(t);bw=t is None or n>30;w=70 if bw else max(8,n*P);x=(x0+x1-w)/2;h=20+30*Z
 ce([(x0,y),(x1,y),(x+w,y+16),(x,y+16)],U,.12);b0(x,y+16,w,h,U,U,1.8,op=.10)
 if bw:b6(x,y+26,n if K(n,int)else 0,"nt",Z)
 else:co(x,y+26,t[::-1]if a5 else t,Z)
 text(x+w+8,y+30,f"{aL}: {f'{n} nt' if bw else t or 'nothing'}, in place of {aE if 0 < len(aE) <= 30 else f'{len(aE)} nt'}"+(" (read right to left)"if a5 and max(n or 0,len(aE))>1 else ""),11,c=U,b=True);return y+h+22
def cu(S,y,o,m,O,ae):
 R=o[Qh];b,t=R[Qi],R[Qj];q=S.of(b[SR]);tq=S.of(t[SR]);a,e=b[Kt],b[Ku]
 if not m or not q:return b7(S,y,[(dict(location=b,state=o[Ko]),O[id(b)],None,None)],ae)
 minus=m["minus"];y=b8(24,y+14,q,", base sequence, forward strand on top");J=sorted((m[Qe],m[Qf]))
 W=bj(q,[(a,e),(J[0],)*2,(J[1],)*2],9,150);y+=18;yr=y+b9(q,ae)+6;cp(W,yr,ae,[a,e]);jl,jr,xs,xe=map(W.X,(*J,a,e));E=(W.x0,jl),(jr,W.x1)
 for l,r in E:b0(l,yr-12,r-l,54,Q1)
 b0(xs,yr-10,xe-xs,50,ap,ap,1.6,op=.16);cd(W,yr,True)
 for x,c in((xs,ad),(xe,aD)):b1(x,y-10,x,yr+41,c,1.8,top=1)
 s=f"start {a:,}";text(xs-8,y-3,s,11,Ku,ad,True);text(xe+8,y-3,f"end {e:,}",11,c=aD,b=True);b2(xs-20-6.2*len(s),y-7,O[id(b)])
 aE=q.get(a,e,False);y=result(xs,xe,yr+43,o[Ko],Ko,aE,True);text(24,y+12,tq.label if tq else "Transcript",12.5,b=True);text(24,y+26,t[SR].get(K4,"")+", mapped sequence, "+("reverse strand, so it reads right to left"if minus else "forward strand"),10,c=Qx);ym=y+78
 b0(xs,ym-10,xe-xs,20,ap,ap,1.6,op=.16)
 for k,(l,r)in enumerate(E):
  d=Qf if k!=minus else Qe;on=d==t[Ql];x=r if k==0 else l;c=av if on else "#999"
  b0(l,ym-12,r-l,24,Q1,"#000",1.3);text((l+r)/2,ym+26,f"exon {m['exon'] + (d == Qf)}",10.5,Qr,Qo,i=True)
  b1(x,ym-40,x,ym+14,c,2.2 if on else 1.2,top=1);text(x+16*k-8,ym-32,f"anchor {t[Qk]:,}, {d} side"+(""if on else " (not used)"),11,Kt if k else Ku,c,on)
  if on:xj=x
 for w,l,r,u,v in W.it:
  s=q.get(l,r,False)
  if w:co(u,ym,s.translate(aA)if minus else s,0,op=lambda i,u=u:.45 if jl<u+(i+.5)*P<jr else 1)
  else:b6(u,ym,r-l,"nt",0)
 cx(W.x0,W.x1,ym,0,a5=minus)
 for k,z,c,yy in((Kw,xe if minus else xs,ad,ym+44),(Kx,xs if minus else xe,aD,ym+60)):
  d=1 if xs+xe>2*xj else-1;b1(z,ym-12,z,yy+3,c,1.6,top=1);b1(xj,yy,z,yy,c,1.8)
  if abs(z-xj)>6:tip(z,yy,d,c)
  text((max if d>0 else min)(xs,xe,xj)+8*d,yy+4,f"{k} {aF(t.get(k))}",11,Kt if d>0 else Ku,c,True)
 b1(xj,ym+14,xj,ym+64,av,1,"2 2");return result(xs,xe,ym+65,o[Kp],Kp,rc(aE)if minus else aE,False,minus)+8
def cw(S,y,o,O,ae):
 l=o[LO]
 if not(K(l,dict)and S.of(l.get(SR))and len({Kt,Ku}&set(l))==1):return y
 y,_,x=cj(S,24,y,l,O[id(l)],ae,al[0]);text(24,y+12,f"The molecule ends here. Bases to the {Qe if b4(l)[1] else Qf} are part of it.",10.5,c=Q0);return y+28
def cm(S,y,o,O):
 b3=lambda l:l.get(SR)or{};name=lambda l:b3(l).get(K4)or b3(l).get(RG,"?")[:12];bO,x,ay,bl,aV,aS={},40,None,0,[],[];y+=26;C=o[K1]
 bR=[Qo,Qn,"#b85c00","#1d4f91","#8f1420"]
 def bar(a,b,w=170):
  nonlocal x,bl
  l=a or b;c=bO.setdefault(name(l),bR[len(bO)%5]);p,r=(z and z[b4(z)[0]]for z in(a,b));bD=Kt in a if a else Ku in b;a4=True
  if a and b:P0,R0=Q(p,0),Q(r,1);a4=name(a)==name(b)and b4(a)!=b4(b)and(P0<R0 if bD else P0>R0)
  bl+=not a4;b0(x,y,w,20,c,r=2,op=.28 if a4 else.08);d=1 if bD else-1
  for i in range(3):u=x+w*(i+1)/4;tip(u+5*d,y+10,d,c,9)
  text(x+w/2,y-7,name(l)+(""if bD else ", reverse"),10.5,Qr,c,True)
  if a:text(x+5,y+33,aF(p),9,c=Q0)
  if b:text(x+w-5,y+33,aF(r),9,Ku,Q0)
  for k,i in enumerate(aV):z=x+w*(k+1)/(len(aV)+1);ce([(z,y+10),(z-6,y-2),(z+6,y-2)],U);aS.append((z,i,U))
  aV.clear();x+=w
 for i,c in enumerate(C,1):
  if not K(c,dict):continue
  if c[Ks]==Q3:
   if i>1:bar(ay,c[LO])
   b0(x,y-4,6,28,av);aS.append((x+3,i,av));x+=6;ay=c[LO]if i==1 else None
  elif c[Ks]==Qp:
   A=c["component"];L=A[a1];lk=A.get(Kn);t=(lk or{}).get(an,"");aB=c.get("orientation")==Q4
   if aB:L=L[::-1];t=rc(t)
   bar(ay,L[0]);w=40 if lk else 8;b0(x,y-5,w,30,Qt,av,1.8,"4 2"if lk else "");aS.append((x+w/2,i,av))
   if lk:text(x+w/2,y+14,t if 0<len(t)<6 else Kn,9,Qr,U,True)
   x+=w;ay=L[1]
  else:aV.append(i)
 if ay:bar(ay,None)
 for z,i,c in aS:b1(z,y+24,z,y+42,"#888",1,"2 2");b2(z,y+48,i,c)
 text(24,y+76,"Components in order, 5' to 3', not to scale."+(" Pale pieces do not connect: check start, end and orientation there."if bl else ""),10.5,c=Qm if bl else Q0);return y+92
 # ---- object cards
CW,bm=322,40
def cards(x,y,o,O):
 a2={}
 def card(o,ax,y):
  t=o[Ks];c,bg=ar[t];X=x+ax*(CW+bm);ak=[];bC=aC[t][0]
  for k in ag(t,1)+[k for k in aQ+ag(t,2)if k not in(Ks,K4,"digest")or k==K4 and not bC]:
   if k not in o:continue
   for i,v in enumerate(o[k]if K(o[k],list)and k in(a1,K0,K1,Kr)else[o[k]]):ak.append((k+(f"[{i}]"if K(o[k],list)and k not in(Kt,Ku,Kv,Ki,Kw,Kx)else ""),k,v,k in ag(t,1)))
  h=26+15*bool(bC)+17*len(ak)+6;b0(X,y,CW,h,bg,c,1.4,r=5);b0(X,y,CW,21,c,r=5);b0(X,y+12,CW,9,c);text(X+9,y+15,t,12,c=Qt,b=True)
  if t in aX:text(X+CW-8,y+15,"draft",9.5,Ku,Qt,i=True)
  if id(o)in O:b2(X+CW-(44 if t in aX else 14),y+10.5,O[id(o)],"#0b4d43")
  ry=y+36
  if bC:text(X+9,ry,aO(o),9,aK=True,c="#333");ry+=17
  a9,aw=[],y+h
  for aL,k,v,aH in ak:
   b0(X+9,ry-7,6,6,c if aH else Qt,c,1);text(X+20,ry,aL,10.5,b=aH,i=not aH,c="#111"if aH else "#666");vx=X+26+6.1*len(aL)
   if K(v,dict)and v.get(Ks)in aC:text(X+CW-9,ry,v[Ks],10,Ku,ar[v[Ks]][0],i=True);a9.append((ry-3.5,v))
   else:
    if k==Kr:v=v["value"]
    v="true"if v is True else "false"if v is False else f"[{', '.join('null' if z is None else str(z) for z in v)}]"if K(v,list)else str(v);m=max(6,int((X+CW-9-vx)/5.5));bY=ad if k in(Kt,Kw)else aD if k in(Ku,Kx)else "#111"if aH else Qx
    text(X+CW-9,ry,v if len(v)<=m else v[:m-3]+"...",9,Ku,bY,k in(Kt,Ku,Kw,Kx),aK=True)
   ry+=17
  cy=y
  for n,(r,v)in enumerate(a9):
   key=f"{ax}{json.dumps(v, sort_keys=True)}"if v[Ks]==aR else None;mx=X+CW+bm-12-7*(n%5)
   if key not in a2 or key is None:
    at,b=cy,card(v,ax+1,cy);cy=b+12;aw=max(aw,b)
    if key:a2[key]=(x+(ax+1)*(CW+bm),at)
    tx=X+CW+bm
   else:tx,at=a2[key];mx=tx-8
   D.add(f'<path d="M{X+CW:.1f} {r:.1f} H{mx:.1f} V{at+10.5:.1f} H{tx-5:.1f}" fill="none" stroke="{ar[v[Ks]][0]}" stroke-width="1.5"/>');tip(tx,at+10.5,1,ar[v[Ks]][0])
  return aw
 return card(o,0,y)
def ck(o,f):
 if K(o,dict):
  f(o)
  for v in o.values():ck(v,f)
 elif K(o,list):
  for v in o:ck(v,f)
  # ---- compact notation: chips, labelled text and short text
a3=lambda t:aC[t][0]or re.sub("[a-z]","",t)
bB=lambda v:"?"if v is None else f"[{','.join(map(bB, v))}]"if K(v,list)else str(v).lower()if K(v,bool)else str(v)
aP=lambda q:f'"{q if len(q) <= 40 else q[:15] + "..." + q[-15:]}"'
ah=lambda r:r if K(r,str)else r.get(K4)or r[RG]
def cg(o,bq):
 t=o[Ks];v=lambda k:bB(o[k])if k in o else "";bd=lambda a,b:[(v(a),ad),"..",(v(b),aD)];bc=lambda k,j:sum(([j,x]for x in o[k]),[])[1:];l=o.get(LO)
 if t==aR:return[ah(o)]
 if t==SL:return([ah(o[SR])+":"]if SR in o else[])+bd(Kt,Ku)
 if t==Km:return[f"{ah(o[SR])}:{o[Qk]}{o[Ql][0].upper()}"]+["(",*bd(Kw,Kx),")"]*(Kw in o or Kx in o)
 if t==Qa:return[aP(o[an])]
 if "Expression"in t:return[(v(Ki)or "?")+(f"r{o[K9]}"if t[0]=="R"else "n")]
 if t==Kk:return[l," > ",o[Kq]]
 if t==Kj:return[o[Qi]," ~ ",o[Qj]]
 if t==Qg:
  r=o[Qh];a,b=o[Ko],o[Kp]
  return[r," > ",a," ~ ",b]if bq or K(r,str)else[r[Qi]," > ",a," ~ ",r[Qj]," > ",b]
 if t==Kl:a,b=o[a1];return[a," :: "]+([o[Kn]," :: "]if Kn in o else[])+[b]+([" hom"if o[Kh]else " nohom"]if Kh in o else[])
 if t==Q3:return[l,"|"]if K(l,dict)and Ku in l else["|",l]
 if t==Qp:return[{"forward":"+",Q4:"-"}.get(v("orientation"),"")+"(",o.get("component","?"),")"]
 if t==Ky:return[(ah(o[SR])+":"if SR in o else "")+"{",*bc(K0," & "),"}"]
 if t==Kz:return bc(K1," ; ")
 return[l,f" x{v(Kv)}"if Kv in o else f" = {o[K3]}"]
def short(o,top=1):
 aq=[(a3(o[Ks])+" ",ar[o[Ks]][0])]*top
 for p in cg(o,0):aq+=short(p,0)if K(p,dict)else[p if K(p,tuple)else(p,Qu)]
 return aq
def labelled(o):
 t=o[Ks];aq=[]
 if t==aR:return[(ah(o),Qu)]
 for k in ag(t,1)+[Kh]+[SR]*(t==Ky):
  for x in(o[k]if k in(a1,K0,K1)else[o[k]])if k in o else():
   bu={Kt:Ku,Ku:Kt,Kw:Kx,Kx:Kw}.get(k)
   if aq:aq.append((", ",Qu))
   if k in(Kn,Kh)or k==SR and t[0]=="C"or bu and bu not in o:aq.append((k+"=",Qu))
   aq+=labelled(x)if K(x,dict)else[(aP(x)if k in(an,K3)else bB(x),ad if "tart"in k else aD if bu else Qu)]
 return[(a3(t),ar[t][0]),("(",Qu),*aq,(")",Qu)]
az=lambda g:6.65*sum(len(t)for t,c in g)
def cs(x,y,g):
 D.w=max(D.w,x+az(g));D.add(f'<text x="{x:.1f}" y="{y:.1f}" font-size="11" font-family="Menlo, monospace">'+"".join(f'<tspan fill="{c}"'+Qs*(c!=Qu)+f">{bQ(t)}</tspan>"for t,c in g)+"</text>")
def flow(x,y,g):
 af,aU=[],[]
 for s in g+[("","")]:
  aU.append(s)
  if s[0][-1:]in " ":
   if af and az(af+aU)>980:cs(x,y,af);y+=17;x=44;af=[]
   af+=aU;aU=[]
 cs(x,y,af);return y
def chip(o,O,bb,top=0):
 t=o[Ks];c,bg=ar[t];n=O.get(id(o));aL=t if top else a3(t);aT=7*len(aL)+10+20*bool(n);P_=cg(o,1);bf=any(K(p,dict)for p in P_);it=[]
 for p in P_:
  if K(p,dict):it.append(chip(p,O,bb-14));continue
  s,k=p if K(p,tuple)else(p,Qu)
  if bf:s=s.strip(" (){}")
  if it and K(it[-1],list):it[-1].append((" "*bf+s,k))
  elif s:it.append([(s,k)])
 ak,x,h=[[]],aT+10,18
 for i in it:
  w=az(i)if K(i,list)else i[0]
  if x+w+24*(not K(i,list))>bb and ak[-1]:ak.append([]);x=5
  ak[-1].append((x,i));x+=w+7
 hs=[max([18]+[i[1]for _,i in r if not K(i,list)])for r in ak];W=max([aT+5]+[x+(az(i)if K(i,list)else i[0])+6 for r in ak for x,i in r]);H=sum(hs)+4*len(hs)+4
 def cq(x,y):
  b0(x,y,W,H,bg,c,1.3,r=4);m=y+4+hs[0]/2;b0(x+3,m-8,aT,16,c,r=2);text(x+8,m+4,aL,11,c=Qt,b=True)
  if n:b2(x+aT-8,m,n,"#0b4d43")
  y+=4
  for r,h in zip(ak,hs):
   for u,i in r:cs(x+u,y+h/2+4,i)if K(i,list)else i[2](x+u,y+(h-i[1])/2)
   y+=h+4
 return W,H,cq
aN=dict(chips="Chips",labelled="Labelled text",short="Short text")
def compact(x,y,o,O,bs,key):
 for f in bs:
  text(x,y+10,aN[f],10,c=Qx);y+=16
  if f=="chips":w,h,cq=chip(o,O,1000,1);cq(x,y);y+=h+14
  else:g=labelled(o)if f=="labelled"else short(o);print("".join(t for t,_ in g));y=flow(x,y+12,g)+18
 if key:
  bP={};ck(o,lambda d:bP.setdefault(d.get(K4),d[RG])if d.get(Ks)==aR else None)
  for t in[aO(o)]*bool(aC[o[Ks]][0])+[f"{a} = {r}"for a,r in bP.items()if a]:text(x,y+6,t,9.5,aK=True,c=Qx);y+=14
 return y
def render(M,ae=(Qv,Qw),title=None,ai=(Q5,)):
 S=aZ();S.by={k:bA(v)for k,v in M["sequences"].items()};D.__init__();y=84
 for n,it in enumerate(M["items"]):
  o=it[Q6];cr(o);O={};ck(o,lambda d:O.setdefault(id(d),len(O)+1)if d.get(Ks)==SL else None);t=o[Ks]
  if t==Kz:O={id(c):i for i,c in enumerate(o[K1],1)}
  if n:b1(24,y-12,1040,y-12,"#bbb")
  L=o.get(LO)
  if t==Kk and K(L,dict)and Kt in L and Ku in L:y=b7(S,y,[(o,O[id(L)],it.get(Q7),None)],ae)
  elif t==Ky and all(K(a,dict)and K(a.get(LO),dict)and Kt in a[LO]and Ku in a[LO]for a in o[K0])and len({(a[LO].get(SR)or o.get(SR)or{}).get(RG)for a in o[K0]})==1:y=b7(S,y,[(a,O[id(a[LO])],w,o.get(SR))for a,w in zip(o[K0],it.get(Q7)or[None]*99)],ae)
  elif t==SL and Kt in o and Ku in o:y=b7(S,y,[(dict(location=o),1,None,None)],ae)
  elif t==Kl:y=cv(S,y,o,O,ae)
  elif t in(Q2,K2):y=copies(S,y,o,O.get(id(L),1))
  elif t==Qg and K(o[Qh],dict)and all(K(v,dict)for v in o[Qh].values()if not K(v,str)):y=cu(S,y,o,it.get("map"),O,ae)
  elif t==Q3 or t==SL:y=cw(S,y,o if t==Q3 else dict(location=o),O,ae)
  elif t==Kz:y=cm(S,y,o,O)
  if Q5 in ai:y=cards(24,y+4,o,O)+14
  y=compact(24,y+4,o,O,[v for v in ai if v in aN],ai and Q5 not in ai)+20
 W=max(D.w+24,900);text(24,34,title or M.get("title")or "VRS objects",20,b=True);text(24,53,"GA4GH VRS 2.1.1. Locations use inter-residue numbers, start at 0, and are always on the forward strand of the named sequence.",11,c=Q0)
 if Q5 in ai:b0(25,62,6,6,Q0,Q0);text(36,69,"in the digest, so it changes the identifier",10.5,b=True,c=Q0);b0(280,62,6,6,Qt,Q0);text(291,69,"descriptive, not in the digest",10.5,i=True,c=Q0)
 if{Q5,"chips"}&{*ai}:x=464 if Q5 in ai else 32;b2(x,65,1);text(x+12,69,"links to the drawing",10.5,c=Q0)
 return f'<svg xmlns="http://www.w3.org/2000/svg" width="{W:.0f}" height="{y:.0f}" viewBox="0 0 {W:.0f} {y:.0f}" font-family="Liberation Sans, Arial, Helvetica, sans-serif"><rect width="100%" height="100%" fill="#fff"/>'+"\n".join(D.o+D.top)+"</svg>"
 # ---- command line
def ct(S,o):
 aB={v:k for k,v in SQ.items()}
 def f(d):
  if d.get(Ks)in(SL,Km)and K(d.get(SR),dict):d[SR].setdefault(Ks,aR)
  if d.get(Ks)!=aR:return
  r=d.get(RG);a=next((z for z in(d.get(K4),d.get("name"),*d.get("aliases",[]))if re.fullmatch(r"[NX][A-Z]_\d+\.\d+",str(z).split(":")[-1])),None);a=aB.get(r)or a and a.split(":")[-1]
  if a:
   t=S[a].d[K8];d.setdefault(RG,t);d.setdefault(K4,a)
   if d[RG]!=t:F(f"{a} is {t}, but the file says {d[Kb]}")
 ck(o,f)
def gather(S,o):
 def f(d):
  q=S.of(d.get(SR))if d.get(Ks)==SL else None
  if not q:return
  P0=[p for k in(Kt,Ku)for p in(d.get(k)if K(d.get(k),list)else[d.get(k)])if p is not None]
  if any(not 0<=p<=q.n for p in P0):F(f"{q.id} has {q.n} residues, so {P0} is outside it")
  if len(P0)>1 and max(P0)-min(P0)<=2000:q.get(min(P0)-40,max(P0)+40)
  for p in P0:q.get(p-40,p+40)
 ck(o,f)
def make(a):
 S=aZ();I=[];gm=json.load(open(a.model))if a.model else None
 if gm:
  n=len(gm[an]);g=gm[an];S.by={};tx="".join(g[u:v]for u,v in gm["exons"]);bM=lambda Y,q,aa,aL:S.by.__setitem__(Y,bA(dict(id=Y,length=len(q),alphabet="aa"if aa else "na",refget="SQ."+bt(q.encode()),label=aL,parts=[[0,q]])))
  bM(gm[Qb],tx,0,f"{gm['gene']} transcript");c=S[gm[Qc]];c.parts.append([gm[Kt],rc(g)if gm["strand"]=="-"else g])
  if gm.get(Qd):bM(gm[Qd],gm[K5],1,f"{gm['gene']} protein")
 for t in a.what:
  if t.endswith(".json"):
   d=json.load(open(t))
   if K(d,dict)and "junctions"in d:
    for j in d["junctions"]:
     if "b"not in j:o={Ks:Q3,LO:loc(S,j["a"][an],**{k:j["a"][k]for k in(Kt,Ku)if k in j["a"]})};I.append(dict(vrs=o))
     else:I.append(cb(S,*[(j[k][an],{f:j[k][f]for f in(Kt,Ku)if f in j[k]})for k in "ab"],j.get(Kn)or ""))
   else:
    for o in d if K(d,list)else[d]:ct(S,o);I.append(dict(vrs=o))
  elif re.search(r":(start|end)=",t):
   Y,d=span(t);L=loc(S,Y,**d)
   if a.copies:v=[int(z)if z!="?"else None for z in a.copies.split("..")];I.append(dict(vrs={Ks:Q2,LO:L,Kv:v[0]if len(v)==1 else v}))
   if a.change:I.append(dict(vrs={Ks:K2,LO:L,K3:a.change}))
   if not a.copies and not a.change:I.append(dict(vrs=L))
  elif gm:I+=levels(S,gm,t)
  else:*v,a0=parse(S,t);o,w=b5(S,*v,(a0,t))if a0!="spdi"else b5(S,*v,("spdi",t));I.append(dict(vrs=o,written=w))
 if a.join:I.append(cb(S,*a.join,a.linker))
 if a.cis:
  if len(I)<2 or any(i[Q6][Ks]!=Kk for i in I)or len({i[Q6][LO][SR][RG]for i in I})>1:F("--cis needs two or more alleles on one sequence")
  I=[dict(vrs={Ks:Ky,K0:[i[Q6]for i in I]},written=[i.get(Q7)for i in I])]
 if not I:F("nothing to describe")
 for i in I:cr(i[Q6]);gather(S,i[Q6])
 for i in I:i[Q6]={K4:aO(i[Q6]),Ks:i[Q6][Ks],**i[Q6]}
 return dict(title=a.title or " and ".join(re.sub(r".*/|\.json$","",t)for t in a.what+(a.join or[])),items=I,sequences={k:q.d for k,q in S.by.items()})
def main():
 A=argparse.ArgumentParser(description=__doc__);sub=A.add_subparsers(dest="cmd",required=True)
 p=sub.add_parser("make");ao=p.add_argument;ao("what",nargs="*");ao("--model");ao("--cis",action="store_true");ao("--join",nargs=2,metavar=("A","B"));ao("--linker",default="");ao("--copies");ao("--change",choices=aj);ao("--title");ao("-o",required=True)
 p=sub.add_parser("draw");ao=p.add_argument;ao("file");ao("-o",required=True);ao("--numbering",choices=["both",Q8,Qw,Qq],default="both");ao("--objects",default=Q5);ao("--title")
 a=A.parse_args()
 if a.cmd=="make":
  M=make(a);json.dump(M,open(a.o,"w"),indent=1);print("wrote",a.o)
  for i in M["items"]:print(i[Q6][Ks],i[Q6][K4])
  return
 M=json.load(open(a.file));V=[v for v in a.objects.split(",")if v!=Qq]
 for v in V:
  if v!=Q5 and v not in aN:F("--objects takes none, or any of cards, chips, labelled and short, with commas")
 ae={"both":(Qv,Qw),Q8:(Qv,),Qw:(Qw,),Qq:()}[a.numbering];open(a.o,"w").write(render(M,ae,a.title,V));print("wrote",a.o)
if __name__=="__main__":main()
```
