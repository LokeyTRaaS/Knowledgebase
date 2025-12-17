# Lokey Randomness Analysis

This folder collects **datasets, artifacts, and logs** used to validate Lokey TRNG output.  Every run is stored in a **timestamped folder** for reproducibility and iterative open-source sharing.


## Structure

```
analysis/
├── YYYY-MM-DD/
│   ├── datasets/       # Raw TRNG output
│   ├── artifacts/      # Plots, bitmaps, histograms
│   ├── logs/           # Dieharder, NIST STS, other tests
│   └── ReadMe.md       # Methodology and observations
└── ReadMe.md            # This overview
```

**Naming convention:** `YYYY-MM-DD` ensures chronological clarity.  

## Workflow

1. Collect raw entropy → `datasets/`  
2. Analyze & visualize → `artifacts/`  
3. Run statistical tests → `logs/`  
4. Document observations → `ReadMe.md`  

Use **UV** as the default package manager to install dependencies for analysis scripts.  
Each timestamped folder is **self-contained and reproducible**.


## Contribution & Iteration

- New analysis → new timestamped folder  
- Include all datasets, artifacts, and logs  
- Document methodology clearly  
- Iteratively share findings; keep everything **open-source and auditable**


## References

- **Manifesto:** [../manifesto.md](../manifesto.md)  
- **Knowledgebase Overview:** [../ReadMe.md](../ReadMe.md)

**Principle:** Transparency, auditability, reproducibility — every bit of entropy verified.