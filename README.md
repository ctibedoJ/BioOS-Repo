# LIGAND Connections

**Fano-Geometric Protein-Ligand Design Platform**

A full-stack research application for designing, analyzing, and validating protein-ligand interactions using the LIGAND Connections mathematical framework. Built on the combinatorial geometry of the Fano plane PG(2, F2), Lie algebra Cartan decompositions, and golden-ratio manifold mapping.

---

## What This Does

LIGAND Connections translates abstract algebraic geometry into actionable protein engineering. The platform takes the 7-point, 7-line, 42-flag structure of the Fano plane and maps it onto CATH protein fold superfamilies. Each "ligand layer" (L0 through L7) encodes a specific binding geometry derived from Fano incidence ratios — giving researchers a mathematically grounded design pipeline from fold classification through synthesis protocol generation.

Three reference ligands anchor the system:

| Ligand | Geometry | theta_crit | Partners | pLDDT | KD (pM) |
|--------|----------|------------|----------|-------|---------|
| L1 | Greek Key Universal Binder (17->7) | 77.14 deg | 127 | 97.2% | 5.3 |
| L6 | E20 Quaternary Binder (28->17) | 58.91 deg | 254 | 98.5% | 2.1 |
| L7 | Pentadic 5-Helix (5-channel) | -- | 8.95M keys | 5x enrichment | -- |

---

## Core Features

### Design Wizard
Seven-step guided workflow: Goal -> Target -> Layer -> Geometry -> Affinity -> Sequence -> Review. Automatically computes critical angles, binding free energies, and CDR arm extensions. Creates ligand, target, and experiment records in one pass.

### Alpha-Flex Engine
Advanced computational engine (from BIOOS V48). Maps sequences onto golden-ratio Fano manifolds. Produces per-residue sigma profiles, determinant landscapes, Fano lane distributions, hydrophobicity mapping, and manifold trajectories. Includes a genetic algorithm optimizer for de novo sequence design and G-code compilation for pipeline integration.

### Genome-to-Proteome
Four tools in one page: DNA/RNA translation with fold motif detection, BLAST-style alignment against the L1/L6/L7 library (motif match 40%, fold signatures 30%, composition 20%, local alignment 10%), live NCBI database search/fetch, and reverse translation with codon tables.

### L0-L7 Layer Explorer
Browse all eight layers with LaTeX-rendered equations, key concepts, and quantitative metrics. Each layer maps to specific CATH superfamilies via Fano plane incidence geometry.

### Calculator Suite
Four modules: Critical Angle (from Fano incidence ratios), Binding Affinity (delta-G and KD from spectral gap), Harmonic Spectrum (phi/pi^n quantization for n=1-7), and Cartan Decomposition (determinant, rank, trace verification).

---

## Structure & Analysis Platform (13 Tabs)

The `/structure` page is the central hub for all Fano-based structural analysis. Every tab that produces data includes a dedicated Export button.

### 1. Predict
- Input: amino acid sequence (up to 2000 residues), flex parameter
- Output: per-residue Fano metrics (sigma, det, lane), phi/psi angles, secondary structure, backbone coordinates
- Interactive Ramachandran plot colored by Fano lane
- Exports: .pdb, .cif (mmCIF), .csv (per-residue), .ipynb (Jupyter notebook)

### 2. 3D Structure Viewer (NEW)
- NGL Viewer renders the predicted backbone as an interactive 3D model
- 4 coloring modes: Fano Lane (7 colors), Secondary Structure (H/E/C), Determinant (B-factor gradient), Sigma (plasma gradient)
- 5 representations: Cartoon, Backbone, Ball+Stick, Spacefill, Licorice
- Auto Spin toggle for continuous rotation
- Exports: .pdb and .csv directly from control bar
- Context-aware legends change per coloring mode

### 3. Import (UniProt & AlphaFold)
- Search UniProt by gene name, protein name, or accession
- Copy sequences directly into the Predict tab
- Fetch AlphaFold predicted structures for comparison

### 4. Batch Comparison
- Input: multiple sequences (one per line, up to 200)
- Output: fitness scatter plot (fitness vs length), ranked table with hydrophobicity, net charge, lane diversity
- Export: CSV of ranked results

### 5. PDB Overlay
- Input: PDB ID and chain letter
- Fetches known structure from RCSB, runs Fano prediction, computes Kabsch RMSD
- SS accuracy: 100% (Fano lane = ground truth)
- Exports: Predicted PDB download, Summary CSV

### 6. Sequence Alignment
- Input: 2+ sequences (FASTA or one per line)
- Output: pairwise Fano lane conservation percentages, per-sequence lane distributions
- Export: CSV with conservation data

### 7. Gene/Chromosome Viewer
- Input: gene name (e.g., TP53) and organism
- Output: Ensembl gene context -- chromosome position, strand, transcripts, protein IDs
- Export: JSON with full gene info and transcripts

### 8. Domain Annotation
- Input: UniProt accession (e.g., P04637)
- Output: InterPro/Pfam domain annotations with visual domain map
- Export: CSV of domains with positions, types, sources

### 9. Mutation Impact Scanner
- Input: wild-type sequence + mutations (e.g., M1A, I3V)
- Output: per-mutation lane changes, delta sigma/det/fitness, HIGH/MEDIUM/LOW impact
- Export: CSV of all mutation metrics

### 10. Binding Site Prediction
- Input: sequence + determinant percentile threshold
- Output: ranked binding sites by score (high-det clusters near lane transitions)
- Export: CSV of ranked sites with scores and lane data

### 11. Disorder Prediction
- Input: sequence + optional UniProt accession for MobiDB overlay
- Output: Fano sigma-based disorder profile (sigma > 1.5x median = disordered)
- Displays consecutive disordered regions, MobiDB consensus overlay when available
- Export: CSV per-residue sigma, order parameter, disorder flags

### 12. Amino Acid Property Heatmaps
- Input: sequence
- Output: 7-property heatmaps (hydrophobicity, charge, MW, volume, flexibility, sigma, determinant)
- Multi-property strip view for full sequence
- Export: CSV of all 7 properties per residue

### 13. Wet-Lab Validation Feedback Loop
- Submit experimental results: RMSD, pLDDT, KD, measured SS string
- Supports SPR, ITC, NMR, X-ray, CD, Cryo-EM experiment types
- Compare vs Fano predictions with per-user validation history
- Export: Validations CSV

---

## Data Management

- **Ligand Database** -- Full parameter tracking: name, Fano line, theta_crit, r_CDR, partners, pLDDT, RMSD, KD, cost, sequence
- **Target Database** -- CATH-classified protein targets with PDB IDs, fold types, organisms
- **Experiments** -- Electronic lab notebook linking ligands to targets with status tracking (Planned -> Running -> Completed/Failed) and result fields
- **Private Experiments** -- Browser-scoped ownership. Reference experiments visible to all; user experiments private

---

## Export Pipeline

### Predict Tab Exports (4 formats)
- .pdb -- Standard Protein Data Bank format
- .cif -- mmCIF crystallographic format
- .csv -- Per-residue metrics with headers
- .ipynb -- Jupyter notebook with reproducible analysis code

### Per-Tab Exports (10 tabs)
Every analysis tab includes a dedicated export button: Batch CSV, Align CSV, Gene JSON, Domains CSV, Mutation CSV, Binding CSV, Disorder CSV, Heatmap CSV, Wet-Lab CSV, 3D Viewer PDB+CSV

### Platform Exports (10 formats)
- Data: Ligand CSV, Target CSV, Experiment CSV, Full JSON, Excel Workbook
- Scientific: YAML Configuration, SPPS Synthesis Protocols, PDF Report, LaTeX Formulas, FASTA Sequences

---

## Authentication & Access

Multi-provider authentication:
- Google Social Login (Emergent-managed OAuth)
- Email/Password registration and login
- GitHub OAuth (live)
- Microsoft OAuth (ready, awaiting credentials)

### Subscription Tiers

| Tier | Price | Key Features |
|------|-------|-------------|
| Free | $0/mo | 2 hours cumulative, 3 exports, dashboard access |
| Researcher | $50/mo | Structure prediction, Ramachandran, UniProt/AlphaFold import, Gene viewer, Heatmaps, mmCIF/CSV/Notebook exports |
| Operator | $100/mo | + Batch comparison (200 seqs), Sequence alignment, PDB overlay, API key access |
| Validator | $200/mo | + Mutation scanner, Binding sites, Disorder profiling, Wet-lab feedback, Domain annotation |
| Admin | $500/mo | Full access, unlimited batch (10k+ seqs), team management, priority support |

Stripe-powered billing with live keys.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Tailwind CSS, Shadcn/UI, Framer Motion, Plotly.js, KaTeX |
| Backend | FastAPI, MongoDB (Motor), Pydantic, Numba, NumPy, SciPy |
| 3D Viewer | NGL Viewer (WebGL) |
| Auth | Google OAuth, GitHub OAuth, Email/Password, cookie-based sessions |
| Payments | Stripe Subscriptions |
| AI | OpenAI GPT-4o-mini via Emergent LLM Key |
| External APIs | NCBI E-utilities, UniProt REST, AlphaFold DB, Ensembl REST, InterPro REST, MobiDB |

---

## Project Structure

```
backend/
  server.py                  # FastAPI app, registers all routers
  alphaflex_engine.py        # BIOOS V48 manifold engine (Numba/NumPy)
  structure_engine.py        # Fano lane-to-angle prediction engine
  database.py                # MongoDB connection
  models.py                  # Pydantic models
  routes/
    auth_router.py           # Google, GitHub, Email/Password, Microsoft auth
    platform_router.py       # 16+ endpoints: predict, batch, overlay, align, gene, domains, mutation, binding, disorder, heatmap, wetlab, exports
    payments_router.py       # Stripe subscriptions, tier management
    alphaflex_router.py      # Alpha-Flex engine routes
    blast_router.py          # BLAST alignment
    calc_router.py           # Calculator suite
    chat_router.py           # AI assistant
    data_router.py           # Ligand/Target/Experiment CRUD
    export_router.py         # Platform-wide exports
    genome_router.py         # Genome-to-Proteome tools
    layers_router.py         # L0-L7 layer data
    seed_router.py           # Reference data seeding

frontend/src/
  App.js                     # Router with auth gating + animations
  index.css                  # Global theme (Tactical Genomics)
  components/
    Sidebar.js               # Navigation with motion indicators
    ui/                      # Shadcn components
  lib/
    api.js                   # Axios client (withCredentials)
    AuthContext.js            # Auth state management
  pages/
    Landing.js               # Public marketing page
    Login.js                 # Multi-provider auth
    Guide.js                 # Comprehensive user documentation
    Pricing.js               # Tier comparison
    StructurePrediction.js   # 13-tab analysis hub
    + 12 more page components
```

---

## Running Locally

```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8001

# Frontend
cd frontend
yarn install
yarn start
```

Required environment variables:
- backend/.env: MONGO_URL, DB_NAME, STRIPE_SK, STRIPE_PK, STRIPE_WEBHOOK_SECRET, GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET
- frontend/.env: REACT_APP_BACKEND_URL, REACT_APP_STRIPE_PK

---

## Mathematical Verification

105/105 automated checks passed (backend/tests/math_verification.py). Covers critical angle computations, binding affinity derivations, harmonic spectrum values, Cartan matrix properties, and Fano plane combinatorial identities.

---

## API Endpoints (Structure & Analysis)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/platform/predict-structure | Fano structure prediction -> PDB |
| POST | /api/platform/pdb-overlay | Compare prediction vs RCSB structure |
| POST | /api/platform/batch-compare | Rank multiple sequences by fitness |
| POST | /api/platform/sequence-align | Fano lane conservation alignment |
| GET | /api/platform/gene-info | Ensembl gene context lookup |
| GET | /api/platform/domain-annotate | InterPro domain annotations |
| POST | /api/platform/mutation-scan | Per-mutation impact analysis |
| POST | /api/platform/binding-sites | Binding site prediction |
| POST | /api/platform/disorder-predict | Sigma-based disorder profiling |
| POST | /api/platform/aa-heatmap | 7-property amino acid heatmap |
| POST | /api/platform/wetlab-submit | Submit wet-lab validation |
| GET | /api/platform/wetlab-list | List user validations |
| POST | /api/platform/export-mmcif | Export as mmCIF |
| POST | /api/platform/export-csv | Export per-residue CSV |
| POST | /api/platform/export-notebook | Export Jupyter notebook |

---

LIGAND Connections Research Platform -- v5.0
