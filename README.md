# protenix-pipe

Scripts to run [Protenix](https://github.com/bytedance/protenix) — an end-to-end protein structure prediction model — on OATP targets using the Karlgren ligand dataset.

Built to run on an HPC cluster via SLURM.

---

## What's in here

| File | Description |
|---|---|
| `px_karlgren_json_gen.py` | Generates per-ligand Protenix input JSON files from a CSV of SMILES + PDB IDs |
| `px_oatp_karlgren.sb` | SLURM batch script that runs Protenix predictions as a job array |
| `1b1_full.csv`, `1b3_full.csv`, `2b1_full.csv` | Ligand datasets for OATP1B1, OATP1B3, and OATP2B1 (Karlgren set) |

---

## Workflow

### 1. Generate input JSONs

```bash
python px_karlgren_json_gen.py
```

Reads a CSV (e.g. `1b1_full.csv`) with `pdb_id`, `smiles`, and `ligand` columns and writes one JSON per ligand to the output folder. Each JSON encodes a protein–ligand complex in AlphaFold3 dialect, with the OATP sequence hardcoded as chain A and the ligand SMILES as chain B.

Before running, update the following in the script:

```python
excel_file = "1b1_full.csv"          # Input CSV
output_folder = "karlgren_JSON_batch_1b1"   # Local output folder name (for logging)
protein_sequence = "..."             # OATP sequence (already set for OATP1B1)
out_path = "/path/to/output/JSONs"   # Where JSONs are saved on your system
```

### 2. Submit the SLURM job array

```bash
sbatch px_oatp_karlgren.sb
```

Runs Protenix predictions in parallel across all generated JSONs using a SLURM array job. Each task picks up `drug_{SLURM_ARRAY_TASK_ID}.json` from the input folder and writes outputs to a separate directory.

Before submitting, update the paths at the top of the `.sb` file:

```bash
#SBATCH --output=/your/logs/path/%x_%A_%a.out
#SBATCH --array=0-220%10   # Adjust upper bound to match number of JSONs - 1

INPUT_FILE="/your/path/to/JSONs/drug_${SLURM_ARRAY_TASK_ID}.json"
OUTPUT_DIR="/your/path/to/outputs/drug_${SLURM_ARRAY_TASK_ID}"
```

---

## Requirements

- [Protenix](https://github.com/bytedance/protenix) installed and accessible as `protenix` on your PATH
- CUDA-capable GPU (tested on A100)
- SLURM-based HPC cluster
- CUDA 12.4

### Environment setup

```bash
conda env create -f environment.yaml
conda activate px
```

---

## Notes

- Protein sequences are hardcoded per OATP isoform in the JSON generation script. Swap the sequence to target OATP1B3 or OATP2B1.
- The `.sb` script runs 20 seeds per prediction (`101–120`) for ensemble diversity.
- Paths in both scripts are HPC-specific and must be updated for your environment.
- The job array throttle (`%10`) limits concurrent jobs to 10 at a time — adjust as needed based on cluster policies.
