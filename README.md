# GENOME MAP — Interactive Genetics Atlas

GENOME MAP is an interactive, educational genetics explorer. It renders DNA as a rotating 3D double helix, loads real human gene data live from Ensembl, and covers genes, chromosomes, mutations and inheritance in one responsive app.

> Educational tool based on public genomic data. **Not a medical or diagnostic tool.**

## Features

### DNA
- Animated 3D double helix you can rotate, zoom and hover to see each base pair
- Live sequence editor: type or paste A, C, G and T, and the helix rebuilds instantly
- Reverse complement, transcription to mRNA, and translation to protein using the standard codon table
- GC content, base composition and melting-temperature estimate
- Science and Fun display modes, plus light and dark themes

### Genes (live)
- Search any human gene symbol (BRCA1, TP53, CFTR, HBB and more)
- Gene card with location, strand, biotype, length and transcripts
- Exon structure of the canonical transcript
- The first bases of the real gene sequence load straight into the helix
- A neighbouring-genes track (±500 kb) you can click through to explore related genes
- Short educational notes linking famous genes to traits and conditions

### Chromosomes
- Karyogram of human chromosomes 1–22, X and Y, scaled to their real GRCh38 lengths
- Genes you look up are marked on their chromosome

### Mutations
- Substitution, insertion, deletion, frameshift, nonsense, silent and missense
- Side-by-side DNA, mRNA and protein before and after, with the changed codon highlighted
- Sickle-cell preset (HBB codon 6, GAG → GTG, Glu → Val)

### Inheritance
- Monohybrid and dihybrid Punnett squares
- Genotype and phenotype ratios
- "Simulate 100 offspring" to compare chance with expectation
- Presets: Mendel's peas, sickle-cell carriers, simplified eye colour

## Live data

All data comes from the public [Ensembl REST API](https://rest.ensembl.org). No key is needed, and it supports browser requests (CORS).

| Endpoint | Used for |
|---|---|
| `/info/data` | Current Ensembl release |
| `/info/assembly/homo_sapiens` | Chromosome lengths (GRCh38) |
| `/lookup/symbol/homo_sapiens/{symbol}` | Gene details and transcripts |
| `/sequence/region/human/{region}` | Real DNA sequence |
| `/overlap/region/human/{region}?feature=gene` | Neighbouring genes |

## Auto-update and offline mode

- Every time it opens, the app checks the latest Ensembl release and loads a new **Gene of the day**.
- Responses are cached in `localStorage`. If the network is unavailable, saved data or a built-in sample is used and a small offline notice appears.
- Nothing needs manual maintenance.

## Run it

No build step and no dependencies.

```bash
# open index.html directly, or serve the folder:
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

It is a static site, so it works on **GitHub Pages**, **Netlify**, **Vercel**, **Cloudflare Pages**, or any static host. Upload the folder as-is.

## Project structure

```
GENOME-MAP/
├── index.html   # the whole app (HTML, CSS, JS)
└── README.md
```

## Browser support

Current versions of Chrome, Edge, Firefox and Safari, on both desktop and mobile.

## Credits

Genomic data: [Ensembl](https://www.ensembl.org), GRCh38 assembly.

## License

MIT
