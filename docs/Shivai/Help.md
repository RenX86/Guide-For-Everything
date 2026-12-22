Step 1: Ubuntu Prerequisites (One-Time)

  1. Install Docker and allow running it without sudo:
    sudo apt update && sudo apt install -y docker.io python3-venv git
    sudo usermod -aG docker $USER
    newgrp docker
  (Log out and back in if docker ps still asks for sudo.)
  2. If you have an NVIDIA GPU (16 GB VRAM recommended; skip if running CPU-only), install the NVIDIA Container Toolkit https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html:
    sudo apt install -y nvidia-container-toolkit
    sudo nvidia-ctk runtime configure --runtime=docker
    sudo systemctl restart docker

  ──────
  Step 2: Set Up Workspace & Pull Prebuilt Images

    mkdir -p ~/myShivaiProject
    cd ~/myShivaiProject
    git clone https://github.com/pboutinaud/SHiVAi.git

    # Pull the prebuilt SHiVAi image (~4+ GB)
    docker pull vnozais/shivai:latest

    # Optional: pull SynthSeg too (needed ONLY if you want automatic regional brain stats)
    docker pull vnozais/synthseg_shivai:latest

  (Quick GPU check — optional):

    docker run --rm --gpus all vnozais/shivai:latest nvidia-smi
  ──────
  Step 3: Download the AI Models

  Run the standalone downloader (apptainer/download_models.py). No extra Python packages are needed for this step:

    python3 ~/myShivaiProject/SHiVAi/apptainer/download_models.py \
      --docker vnozais/shivai:latest \
      -m all \
      -o "$HOME/myShivaiProject/shivai_models"

  • -m all downloads all latest models (PVS, PVS2, WMH, CMB, LAC, brainmask).
  • To save space, you can download only what you need, e.g. -m PVS2 WMH or -m PVS brainmask.
  • This automatically creates ~/myShivaiProject/shivai_models/auto_config.yml with the exact model paths filled in.
  ──────
  Step 4: Create config.yml

  Copy the auto-generated config:

    cp ~/myShivaiProject/shivai_models/auto_config.yml ~/myShivaiProject/config.yml

  Open ~/myShivaiProject/config.yml and leave model_path and parameters: untouched. Just set the Docker lines at the top:

    model_path: /home/YOUR_USERNAME/myShivaiProject/shivai_models   # keep the absolute path auto-filled here

    container_runtime: docker
    docker_image: vnozais/shivai:latest
    synthseg_docker_image: vnozais/synthseg_shivai:latest           # only needed for --brain_seg synthseg

  │ Use full absolute paths (like /home/alice/...), not ~, inside config.yml.
  ──────
  Step 5: Create a Tiny Python Environment (Only pyyaml)

    python3 -m venv ~/shivai_env
    source ~/shivai_env/bin/activate
    pip install pyyaml
  ──────
  Step 6: Arrange Your MRI Scans

  Put your scans in ~/myShivaiProject/input_data/ using either layout:

  Option A: BIDS (--input_type BIDS, NIfTI only)

  • Folders must start with sub-.
  • Files go inside anat/ (or ses-01/anat/ for multi-session).
  • Filenames must start with the subject ID and have the modality in UPPERCASE (T1w, FLAIR, SWI):

    ~/myShivaiProject/input_data/
    └── sub-01/
        └── anat/
            ├── sub-01_T1w.nii.gz
            ├── sub-01_FLAIR.nii.gz
            └── sub-01_SWI.nii.gz          # only needed for CMB

  Option B: Standard (--input_type standard, simpler filenames, also supports DICOM)

    ~/myShivaiProject/input_data/
    └── sub-01/
        ├── t1/any_name.nii.gz
        ├── flair/any_name.nii.gz
        └── swi/any_name.nii.gz

  Which --prediction needs which scans:

   --prediction                                                       │ Biomarker                                                         │ Required Scans
  ────────────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────
   PVS                                                                │ Perivascular Spaces (mono-modal)                                  │ T1w
   PVS2                                                               │ Perivascular Spaces (bi-modal)                                    │ T1w + FLAIR
   WMH                                                                │ White Matter Hyperintensities                                     │ T1w + FLAIR
   LAC                                                                │ Lacunes                                                           │ T1w + FLAIR
   CMB                                                                │ Cerebral Microbleeds                                              │ SWI (add --use_t1 if T1w is also present)
   all                                                                │ PVS2 + WMH + LAC + CMB                                            │ T1w + FLAIR + SWI
  ──────
  Step 7: Run SHiVAi

  Make sure your venv is active (source ~/shivai_env/bin/activate), then pick one command matching your brain-masking choice:

  Option 1: Automatic Regional Parcellation with SynthSeg (Recommended)

  Gives region-by-region statistics (basal ganglia, periventricular/deep/shallow WM, MARS scale, etc.):

    python3 ~/myShivaiProject/SHiVAi/apptainer/run_shiva.py \
      --in ~/myShivaiProject/input_data \
      --out ~/myShivaiProject/shivai_results \
      --input_type BIDS \
      --prediction PVS2 WMH \
      --brain_seg synthseg \
      --config ~/myShivaiProject/config.yml

  Option 2: Fast Whole-Brain Mask Only (No SynthSeg Needed)

  Uses SHiVAi's built-in AI brain mask (requires brainmask model downloaded in Step 3):

    python3 ~/myShivaiProject/SHiVAi/apptainer/run_shiva.py \
      --in ~/myShivaiProject/input_data \
      --out ~/myShivaiProject/shivai_results \
      --input_type BIDS \
      --prediction PVS \
      --brain_seg shiva_gpu \
      --config ~/myShivaiProject/config.yml

  Option 3: You Already Have FreeSurfer aparc+aseg

  Put *aparc+aseg.mgz (or .nii.gz) inside each subject's anat/ folder (or seg/ for standard), and pass --brain_seg fs_precomp.

  Running Without a GPU (CPU-Only)

  Add --use_cpu and switch the brain segmentation flag to a CPU option:

  • SynthSeg on CPU: --brain_seg synthseg_cpu --use_cpu --ai_threads 8
  • SHiVAi mask on CPU: --brain_seg shiva --use_cpu --ai_threads 8

  Useful Extra Flags

  • Test on 1 subject first: --sub_names sub-01
  • Use standard folder layout instead of BIDS: --input_type standard
  • Delete scratch files after completion: --remove_intermediates
  • Use T2w instead of T1w for PVS: --replace_t1 t2 --inverse_t2
  ──────
  Step 8: Check Your Results

  Everything lands in ~/myShivaiProject/shivai_results/results/:

  • report/sub-01/Shiva_report.pdf — Visual QC + lesion overlays + summary tables per subject.
  • segmentations/<biomarker>_segmentation/sub-01/:
      • *_map.nii.gz — Raw probability map.
      • labelled_*.nii.gz & *_native*.nii.gz — Filtered, numbered lesion clusters (in cropped and original native MRI space).
      • *_census.csv & *_stats.csv — Per-cluster list and per-region counts/volumes (mm³).
  • results_summary/segmentations/<biomarker>_metrics/prediction_metrics.csv — Combined cohort table across all subjects.
  • results_summary/preproc_qc/ — Cohort QC metrics and flagged outliers (failed_qc.json).
  ──────
  What You Can Safely Ignore in the Repo READMEs

  1. "You must build the Docker / SynthSeg images yourself" in step_by_step/README.md — outdated; docker pull vnozais/shivai:latest and docker pull vnozais/synthseg_shivai:latest already exist on Docker Hub.
  2. Apptainer / .sif instructions — only needed on shared HPC clusters where Docker isn't allowed.
  3. Mixed approach (step_by_step_mixed_approach/README.md) — only needed if you want to parallelize across a SLURM cluster (pip install . inside the repo, then run shiva ... --containerized_nodes --
  run_plugin SLURM). On a single Ubuntu workstation with a GPU, run_shiva.py above is all you need.