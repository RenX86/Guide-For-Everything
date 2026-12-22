# SHiVAi on Ubuntu (Docker Quickstart Guide)

On Ubuntu, the simplest and most reliable way to run **SHiVAi** (`pboutinaud/SHiVAi`) is via **Docker** and the prebuilt images on Docker Hub. You do **not** need to build containers from source, download SynthSeg manually from SharePoint, or install TensorFlow, ANTs, or FreeSurfer locally.

---

## Step 1: Ubuntu Prerequisites (One-Time)

### 1.1 Install Docker, Git, and Python venv

```bash
sudo apt update && sudo apt install -y docker.io python3-venv git curl gpg
sudo usermod -aG docker "$USER"
newgrp docker
```

> **Note:** If `docker ps` still asks for `sudo`, log out and log back in so your group membership updates.

### 1.2 Install NVIDIA Container Toolkit (GPU Users Only)

Skip this section if you are running CPU-only. Otherwise, ensure your host NVIDIA driver is already installed (`nvidia-smi` works), then add NVIDIA's APT repository and install the toolkit:

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

*(16 GB VRAM is recommended for GPU inference.)*

---

## Step 2: Set Up Workspace & Pull Prebuilt Images

```bash
mkdir -p ~/myShivaiProject
cd ~/myShivaiProject
git clone https://github.com/pboutinaud/SHiVAi.git

# Pull the prebuilt SHiVAi image (~4+ GB)
docker pull vnozais/shivai:latest

# Optional: pull SynthSeg (needed ONLY if you want automatic regional brain stats)
docker pull vnozais/synthseg_shivai:latest
```

> **Reproducibility tip:** `vnozais/shivai:latest` is actively updated. For multi-week research cohorts, pull and record a specific version tag instead of `:latest` so your pipeline does not silently change mid-study.

**Optional GPU verification:**

```bash
docker run --rm --gpus all vnozais/shivai:latest nvidia-smi
```

---

## Step 3: Download the AI Models

Run the standalone downloader (`apptainer/download_models.py`). No extra Python packages are needed for this step:

```bash
python3 ~/myShivaiProject/SHiVAi/apptainer/download_models.py \
  --docker vnozais/shivai:latest \
  -m all \
  -o "$HOME/myShivaiProject/shivai_models"
```

* `-m all` downloads all latest models (`PVS`, `PVS2`, `WMH`, `CMB`, `LAC`, `brainmask`).
* To save disk space, request only what you need (e.g., `-m PVS2 WMH` or `-m PVS brainmask`).
* This automatically creates `~/myShivaiProject/shivai_models/auto_config.yml` with the exact model paths filled in.

---

## Step 4: Create `config.yml`

Copy the auto-generated config:

```bash
cp ~/myShivaiProject/shivai_models/auto_config.yml ~/myShivaiProject/config.yml
```

Open `~/myShivaiProject/config.yml`. Leave `model_path` and `parameters:` untouched, and set the Docker keys at the top:

```yaml
model_path: /home/YOUR_USERNAME/myShivaiProject/shivai_models  # keep the auto-filled absolute path

container_runtime: docker
docker_image: vnozais/shivai:latest
synthseg_docker_image: vnozais/synthseg_shivai:latest          # only needed for --brain_seg synthseg
```

> **Important:** Always use full absolute paths (e.g., `/home/alice/...`), **not** `~`, inside `config.yml`.

---

## Step 5: Create a Minimal Python Environment

`run_shiva.py` only requires `pyyaml` on the host:

```bash
python3 -m venv ~/shivai_env
source ~/shivai_env/bin/activate
pip install pyyaml
```

---

## Step 6: Arrange Your MRI Scans

Place your scans in `~/myShivaiProject/input_data/` using either layout below.

### Option A: BIDS (`--input_type BIDS`, NIfTI only)

* Subject folders must start with `sub-`.
* Files go inside `anat/` (or `ses-01/anat/` for multi-session datasets).
* Filenames must start with the subject ID and include the modality in **UPPERCASE** (`T1w`, `FLAIR`, `SWI`):

```text
~/myShivaiProject/input_data/
└── sub-01/
    └── anat/
        ├── sub-01_T1w.nii.gz
        ├── sub-01_FLAIR.nii.gz
        └── sub-01_SWI.nii.gz          # only needed for CMB
```

### Option B: Standard (`--input_type standard`, NIfTI or DICOM)

```text
~/myShivaiProject/input_data/
└── sub-01/
    ├── t1/any_name.nii.gz
    ├── flair/any_name.nii.gz
    └── swi/any_name.nii.gz
```

> **Using DICOMs?** Place your DICOM files inside `t1/`, `flair/`, `swi/` and add `--file_type dicom` when running `run_shiva.py`.

### Biomarker-to-Scan Requirements

| `--prediction` | Biomarker | Required Scans |
| :--- | :--- | :--- |
| `PVS` | Perivascular Spaces (mono-modal) | `T1w` |
| `PVS2` | Perivascular Spaces (bi-modal) | `T1w` + `FLAIR` |
| `WMH` | White Matter Hyperintensities | `T1w` + `FLAIR` |
| `LAC` | Lacunes | `T1w` + `FLAIR` |
| `CMB` | Cerebral Microbleeds | `SWI` (add `--use_t1` if `T1w` is also present) |
| `all` | `PVS2` + `WMH` + `LAC` + `CMB` | `T1w` + `FLAIR` + `SWI` |

---

## Step 7: Run SHiVAi

Activate your virtual environment first:

```bash
source ~/shivai_env/bin/activate
```

Because CLI flags in `run_shiva.py` evolve across commits, check the exact `--brain_seg` and CPU options supported by your cloned version before your first run:

```bash
python3 ~/myShivaiProject/SHiVAi/apptainer/run_shiva.py --help
```

### Option 1: Automatic Regional Parcellation with SynthSeg (Recommended)

Generates region-by-region statistics (basal ganglia, periventricular/deep/shallow WM, MARS scale, etc.):

```bash
python3 ~/myShivaiProject/SHiVAi/apptainer/run_shiva.py \
  --in ~/myShivaiProject/input_data \
  --out ~/myShivaiProject/shivai_results \
  --input_type BIDS \
  --prediction PVS2 WMH \
  --brain_seg synthseg \
  --config ~/myShivaiProject/config.yml
```

### Option 2: Fast Whole-Brain Mask Only (No SynthSeg Needed)

Uses SHiVAi's built-in AI brain mask (requires the `brainmask` model from Step 3):

```bash
python3 ~/myShivaiProject/SHiVAi/apptainer/run_shiva.py \
  --in ~/myShivaiProject/input_data \
  --out ~/myShivaiProject/shivai_results \
  --input_type BIDS \
  --prediction PVS \
  --brain_seg shiva \
  --config ~/myShivaiProject/config.yml
```

*(Check `--help` to see if your version uses `--brain_seg shiva` or `--brain_seg shiva_gpu`.)*

### Option 3: Precomputed FreeSurfer `aparc+aseg`

Place `*aparc+aseg.mgz` (or `.nii.gz`) inside each subject's `anat/` folder (or `seg/` for standard layout), and pass `--brain_seg fs_precomp`.

### Running Without a GPU (CPU-Only)

Add `--use_cpu` and verify the exact SynthSeg/threading flags from `--help` (e.g., `--synthseg_cpu` or `--brain_seg synthseg_cpu`, and `--ai_threads 8` if supported).

### Useful Extra Flags

* **Test on one subject first:** `--sub_names sub-01`
* **Use standard folder layout:** `--input_type standard` (add `--file_type dicom` for DICOM inputs)
* **Delete scratch files after completion:** `--remove_intermediates`
* **Use T2w instead of T1w for PVS:** `--replace_t1 t2 --inverse_t2`

---

## Step 8: Check Your Results

Outputs are written to `~/myShivaiProject/shivai_results/results/`:

* `report/sub-01/Shiva_report.pdf` — Visual QC, lesion overlays, and summary tables per subject.
* `segmentations/<biomarker>_segmentation/sub-01/`
  * `*_map.nii.gz` — Raw probability map.
  * `labelled_*.nii.gz` & `*_native*.nii.gz` — Filtered, numbered lesion clusters (cropped and original native MRI space).
  * `*_census.csv` & `*_stats.csv` — Per-cluster list and per-region counts/volumes ($\text{mm}^3$).
* `results_summary/segmentations/<biomarker>_metrics/prediction_metrics.csv` — Combined cohort table across all subjects.
* `results_summary/preproc_qc/` — Cohort QC metrics and flagged outliers (`failed_qc.json`).

---

## Troubleshooting & Notes

* **Permission errors on output/model folders:** Docker containers running as `root` on Linux can leave files owned by `root:root`. Fix ownership anytime with:
  ```bash
  sudo chown -R "$USER:$USER" ~/myShivaiProject
  ```
* **What you can safely ignore in the repo READMEs:**
  1. **Building Docker / SynthSeg images from source** (`step_by_step/README.md`) — unnecessary since `vnozais/shivai:latest` and `vnozais/synthseg_shivai:latest` are prebuilt on Docker Hub.
  2. **Apptainer / `.sif` instructions** — only needed on shared HPC clusters where Docker is not allowed.
  3. **Mixed approach** (`step_by_step_mixed_approach/README.md`) — only needed for SLURM cluster parallelization (`--containerized_nodes --run_plugin SLURM`). On a single Ubuntu workstation, `run_shiva.py` is all you need.