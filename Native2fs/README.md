# Native2fs Pipeline — Projection & QC

A two-script pipeline for projecting BOLD data from native space to
FreeSurfer surface space (`fsaverage` / `fsaverage5` / `fsaverage6`),
exporting surface time series, and generating per-session QC reports
plus an aggregated `QC_ALL.html`.

Scripts:

- **`Native2fs.sh`** — projection
- **`Native2fs_qc.sh`** — QC, optional `-merge_root` to
  refresh the aggregated `QC_ALL.html`

---

## 1. Pipeline Overview

`Native2fs.sh`:

| Step | What it does |
|------|--------------|
| 0    | Environment check, template symlink setup |
| 0b   | Build cortex ROI (GIFTI) from template `lh/rh.cortex.label` |
| 1    | `bbregister` (BOLD → T1); skipped if `-reg` is provided |
| 2    | `mri_vol2surf` to native surface (per hemisphere) |
| 3    | `mri_surf2surf` resample + smooth to target space (per FWHM) |
| 4    | Cortex mask via `wb_command -metric-mask` |
| 5    | Export `.txt` (vertex × frame matrix) |
| 6    | Export CIFTI (3D → `dscalar.nii`, 4D → `dtseries.nii`) |

`Native2fs_qc.sh`:

| Step  | What it does |
|-------|--------------|
| QC-0  | Pre-flight check (tools, template, CIFTI presence) |
| QC-1  | QC material: `T1.nii.gz`, `mean_in_T1.nii.gz`, pial GIFTI, `bold2t1.dat` |
| QC-2  | Figure 1+2: volume in T1 native space (with pial surfaces) |
| QC-3  | Figure 3: projection results on pial and inflated surfaces (per FWHM) |
| QC-4  | Write `qc/qc.html` (atomic) |
| agg   | If `-merge_root` given: refresh `<merge_root>/QC_ALL.html` |

---

## 2. Environment Requirements

### 2.1 Software

Developed and tested against:

| Software    | Version used | Required |
|-------------|--------------|----------|
| FreeSurfer  | 7.2.0        | yes      |
| FSL         | 6.0          | yes (`flirt`, `fslval`) |
| Connectome Workbench | 1.5.0 | yes (`wb_command`) |
| bash        | 5.2.15       | yes      |
| GNU awk     | 4.0.2        | yes      |
| Xvfb        | any          | yes (QC rendering) |
| flock (util-linux) | any   | yes (aggregate lock) |

Other versions may work but can produce slightly different results due
to interpolation details in `mri_surf2surf`, scene format changes in
`wb_command`, or registration differences in `bbregister`. For
reproducibility, pin these versions.

### 2.2 Environment variables

```bash
export FREESURFER_HOME=/path/to/freesurfer          # required
export SUBJECTS_DIR=/path/to/FreeSurfer_Projection/FreeSurfer  # required
export FSLDIR=/path/to/fsl                          # required for --init-fsl
source $FREESURFER_HOME/SetUpFreeSurfer.sh
source $FSLDIR/etc/fslconf/fsl.sh
export PATH=$FSLDIR/bin:$PATH
export PATH=/path/to/workbench/bin_linux64:$PATH
```

Optional:

```bash
export FS_TEMPLATE_DIR=/path/to/template/subjects
# Default: $FREESURFER_HOME/subjects
# Must contain fsaverage / fsaverage5 / fsaverage6.
# Native2fs.sh will create a symlink in $SUBJECTS_DIR if needed.
```

### 2.3 Directory layout (relative to the scripts)

```
<SCRIPT_DIR>/
├── Native2fs.sh
├── Native2fs_qc.sh
├── README.md
├── WB/
│   ├── fsaverage_WB/
│   ├── fsaverage5_WB/
│   └── fsaverage6_WB/
│       ├── avg_thickness.dscalar.nii
│       └── ...                    # other WB template files
└── QC_templates/
    ├── BOLDinT1space.scene
    └── dscalar_dtseries.template.scene
```

`WB/` and `QC_templates/` are required. `Native2fs.sh` and
`Native2fs_qc.sh` must be in the same directory.

### 2.4 Input data layout

`Native2fs.sh` expects the following per-subject / per-session layout
(this matches the batch scripts used in the NJNU_Semantic project):

```
$PROC_ROOT/<SUBJ_PREP>/
├── T1RawH_d2nonly/
│   └── T1RawH/
│       └── <SUBJ_ID>/
│           └── meanCbraBOLD_PA_3mmiso_RUN1_Echo1_SaveBySlc.nii
└── FunRawHARCbRDZ/
    └── FunRawHARCbRDZ/
        └── <SUBJ_ID>/
            ├── <SESS>/
            │   └── dr*.nii          # one BOLD file per session
            └── ...

$SUBJECTS_DIR/<SUBJ_ID>/             # FreeSurfer recon-all output
├── mri/T1.mgz
├── mri/brainmask.mgz
├── surf/lh.pial, rh.pial, ...
└── bold2t1.dat                      # created by bbregister if absent
```

`<SUBJ_ID>` is derived from `<SUBJ_PREP>` by stripping the `_Prep`
suffix (e.g. `S2_Prep` → `S2`).

---

## 3. Quick Start

### 3.1 Single session

```bash
# 1) Projection
bash Native2fs.sh \
    -v    /path/to/dr_run1.nii \
    -fs   /path/to/FreeSurfer/S2 \
    -ts   fsaverage5 \
    -o    /path/to/out/S2_Prep/ses-1 \
    -ref  /path/to/meanCbraBOLD_..._RUN1_Echo1_SaveBySlc.nii \
    -fwhm "0 6" \
    -cortex 1 \
    -F    0

# 2) QC (with aggregate refresh)
bash Native2fs_qc.sh \
    -v    /path/to/dr_run1.nii \
    -fs   /path/to/FreeSurfer/S2 \
    -ts   fsaverage5 \
    -o    /path/to/out/S2_Prep/ses-1 \
    -ref  /path/to/meanCbraBOLD_..._RUN1_Echo1_SaveBySlc.nii \
    -fwhm "0 6" \
    -cortex 1 \
    -F    0 \
    -merge_root /path/to/out
```

### 3.2 Batch loop (recommended)

```bash
#!/bin/bash
set -u

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
NATIVE2FS="$SCRIPT_DIR/Native2fs.sh"
NATIVE2FS_QC="$SCRIPT_DIR/Native2fs_qc.sh"

export SUBJECTS_DIR=/path/to/FreeSurfer
PROC_ROOT=/path/to/ProcessedData
OUT_ROOT_BASE=/path/to/Native2fs_Out

TARGET_SPACE=fsaverage5
FWHM_LIST="0 6"
USE_CORTEX=1
FORCE_RERUN=0          # 0 = resume; 1 = force rerun

T1_TOP=T1RawH_d2nonly
T1_SUB=T1RawH
FUN_TOP=FunRawHARCbRDZ
FUN_SUB=FunRawHARCbRDZ
T1_NII=meanCbraBOLD_PA_3mmiso_RUN1_Echo1_SaveBySlc.nii
FUN_NII_GLOB='dr*.nii'

# Subject list (S2–S17, excluding S7/S11/S16)
SUBJ_LIST=/tmp/subject_list.txt
: > "$SUBJ_LIST"
for n in $(seq 2 17); do
    case $n in 7|11|16) continue ;; esac
    echo "S${n}_Prep" >> "$SUBJ_LIST"
done

LOG_DIR="$OUT_ROOT_BASE/logs"
mkdir -p "$LOG_DIR" "$OUT_ROOT_BASE"

while read -r SUBJ_PREP; do
    SUBJ_ID=${SUBJ_PREP%_*}
    SUBJ_DIR="$SUBJECTS_DIR/$SUBJ_ID"
    T1_NII_PATH="$PROC_ROOT/$SUBJ_PREP/$T1_TOP/$T1_SUB/$SUBJ_ID/$T1_NII"
    FUN_ROOT="$PROC_ROOT/$SUBJ_PREP/$FUN_TOP/$FUN_SUB/$SUBJ_ID"

    [ -d "$SUBJ_DIR" ]    || { echo "skip $SUBJ_PREP: no FS dir"; continue; }
    [ -f "$T1_NII_PATH" ] || { echo "skip $SUBJ_PREP: no mean BOLD"; continue; }
    [ -d "$FUN_ROOT" ]    || { echo "skip $SUBJ_PREP: no FunRaw"; continue; }

    REG_FILE="$SUBJ_DIR/bold2t1.dat"
    FIRST_REG_DONE=0
    [ "$FORCE_RERUN" != "1" ] && [ -f "$REG_FILE" ] && FIRST_REG_DONE=1

    for SESS in $(ls -1 "$FUN_ROOT" 2>/dev/null | sort -V); do
        SESS_DIR="$FUN_ROOT/$SESS"
        [ -d "$SESS_DIR" ] || continue
        BOLD=$(ls "$SESS_DIR"/$FUN_NII_GLOB 2>/dev/null | head -n1)
        [ -z "$BOLD" ] && continue

        OUT_ROOT="$OUT_ROOT_BASE/$SUBJ_PREP/$SESS"
        mkdir -p "$OUT_ROOT"

        REG_ARG=()
        [ "$FIRST_REG_DONE" = "1" ] && REG_ARG=(-reg "$REG_FILE")

        echo ">>> $SUBJ_PREP / $SESS"

        # Projection
        bash "$NATIVE2FS" \
            -v "$BOLD" -fs "$SUBJ_DIR" -ts "$TARGET_SPACE" -o "$OUT_ROOT" \
            -ref "$T1_NII_PATH" -fwhm "$FWHM_LIST" -cortex "$USE_CORTEX" \
            -F "$FORCE_RERUN" -l "$LOG_DIR/${SUBJ_PREP}__${SESS}__project.log" \
            "${REG_ARG[@]}" || { echo "projection failed, skip QC"; continue; }

        [ "$FIRST_REG_DONE" = "0" ] && [ -f "$REG_FILE" ] && FIRST_REG_DONE=1

        # QC (with aggregate refresh)
        bash "$NATIVE2FS_QC" \
            -v "$BOLD" -fs "$SUBJ_DIR" -ts "$TARGET_SPACE" -o "$OUT_ROOT" \
            -ref "$T1_NII_PATH" -fwhm "$FWHM_LIST" -cortex "$USE_CORTEX" \
            -F "$FORCE_RERUN" -l "$LOG_DIR/${SUBJ_PREP}__${SESS}__qc.log" \
            -merge_root "$OUT_ROOT_BASE" \
            || echo "QC failed: $SUBJ_PREP/$SESS"
    done
done < "$SUBJ_LIST"
```

After the loop finishes, open:

```
$OUT_ROOT_BASE/QC_ALL.html
```

---

## 4. Options

### 4.1 Common to both scripts

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `-v`     | yes | — | Absolute path to BOLD (`.nii` / `.nii.gz`) |
| `-fs`    | yes | — | Absolute path to FreeSurfer subject dir |
| `-ts`    | yes | — | `fsaverage` / `fsaverage5` / `fsaverage6` |
| `-o`     | yes | — | Output root; QC goes to `<OUT_ROOT>/qc/` |
| `-ref`   | no  | `-v` | meanBOLD used by `bbregister` / QC Fig1–2 |
| `-reg`   | no  | `<FS_SUBJ_DIR>/bold2t1.dat` | Precomputed registration |
| `-fwhm`  | no  | `0` | Space-separated FWHM list |
| `-cortex`| no  | `1` | `1`=cortex only, `0`=whole hemisphere |
| `-l`     | no  | `<OUT_ROOT>/project.log` or `qc.log` | Log file |
| `-F`     | no  | `1` (`Native2fs.sh`), `0` (`Native2fs_qc.sh`) | `1`=force, `0`=resume |
| `-qc`    | no  | — | Ignored, kept for compatibility |

### 4.2 `Native2fs_qc.sh` only

| Option | Default | Description |
|--------|---------|-------------|
| `-merge_root` | (none) | If given, refresh `<merge_root>/QC_ALL.html` after each successful QC |

---

## 5. Output Layout

Per session:

```
<OUT_ROOT>/
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.lh.native.mgh
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.rh.native.mgh
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.lh.s<FWHM>.mgh
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.lh.s<FWHM>.func.gii
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.lh.s<FWHM>.masked.func.gii
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.rh.s<FWHM>.masked.func.gii
├── <SUBJ_ID>__<BOLD_STEM>__<TARGET_SPACE>__lh__s<FWHM>.txt
├── <SUBJ_ID>__<BOLD_STEM>__<TARGET_SPACE>__rh__s<FWHM>.txt
├── <SUBJ_ID>_<BOLD_STEM>.<TARGET_SPACE>.s<FWHM>.dscalar.nii   (3D input)
│   or .dtseries.nii                                          (4D input)
├── roi_mask/
│   ├── lh.cortex.roi.shape.gii
│   └── rh.cortex.roi.shape.gii
├── qc/
│   ├── qc.html
│   ├── fig_volume_in_t1.png
│   ├── fig3_zstat_s<FWHM>.png
│   ├── T1.nii.gz
│   ├── mean_in_T1.nii.gz
│   ├── lh.pial.surf.gii
│   ├── rh.pial.surf.gii
│   └── bold2t1.dat[.mincost]
├── project.log
├── qc.log
├── .step2_native_*.done
├── .step3_resample_*.done
├── .step4_mask_*.done
├── .step5_txt_*.done
├── .step6_cifti_*.done
└── .qc.done
```

Aggregated:

```
<OUT_ROOT_BASE>/
├── QC_ALL.html
├── .QC_ALL.lock              # created by flock
├── <SUBJ_PREP>/
│   └── <SESS>/...
└── logs/
```

`QC_ALL.html` is a two-pane page: a sidebar listing subjects and
sessions, and an iframe that loads the selected `qc.html`. Missing QC
is shown in red.

---

## 6. Resume Behaviour

Both scripts support resume (`-F 0`):

- `Native2fs.sh` skips steps via `.stepN_*.done` markers and existing
  output files.
- `Native2fs_qc.sh` skips when `.qc.done` exists **and** `qc/qc.html`
  is non-empty. On resume-skip it still refreshes `QC_ALL.html` if
  `-merge_root` is given, so the aggregate stays in sync.

To force a full rerun:

```bash
bash Native2fs.sh    ... -F 1
bash Native2fs_qc.sh ... -F 1 -merge_root "$OUT_ROOT_BASE"
```

**Note:** forcing `Native2fs.sh` to rerun regenerates `bold2t1.dat`
unless `-reg` is given. In the batch loop above, only the first session
of a subject runs `bbregister`; subsequent sessions pass `-reg` to
reuse it.

---

## 7. Troubleshooting

| Symptom | Likely cause / fix |
|---------|-------------------|
| `ERROR: FREESURFER_HOME not set` | `source $FREESURFER_HOME/SetUpFreeSurfer.sh` |
| `WARNING: FSL not available; --init-fsl will fall back to --init-header` | `FSLDIR` not set or `flirt` not in `PATH` |
| `ERROR: missing wb_command` | Add Workbench `bin_linux64` to `PATH` |
| `ERROR: missing Xvfb` | `apt install xvfb` (or load the module) |
| `ERROR: cannot find fsaverage5 template subject` | Set `FS_TEMPLATE_DIR`, or ensure `$FREESURFER_HOME/subjects/fsaverage5` exists |
| `ERROR: no CIFTI found under ...; run Native2fs.sh first` | Projection did not complete; check `project.log` |
| QC figures are blank | Check `qc.log`; ensure `DISPLAY=:99` Xvfb started (the script does this automatically) |
| `wb_command -show-scene` prints `dynconn` errors | Harmless; filtered out by the script |
| `QC_ALL.html` missing entries | Re-run `Native2fs_qc.sh -F 0 -merge_root <OUT_ROOT_BASE>` for the affected session |
| `QC_ALL.html` shows `(no QC)` in red | That session's QC failed or has not run; check `qc.log` |
| `.QC_ALL.lock` file appears under `OUT_ROOT_BASE` | Expected; it is the `flock` lock file |

Logs are written to `<OUT_ROOT>/project.log` and `<OUT_ROOT>/qc.log`
(and to whatever `-l` points to). The batch loop above additionally
writes per-session logs to `$OUT_ROOT_BASE/logs/`.

---

## 8. Notes on Concurrency

- **Projection and QC within one session are sequential**: QC needs the
  CIFTI produced by projection.
- **Across sessions**, `Native2fs_qc.sh` can be run in parallel: each
  session writes its own `qc/` directory, and `QC_ALL.html` refresh is
  serialized via `flock` on `<MERGE_ROOT>/.QC_ALL.lock`.
- **`bbregister`** writes `<SUBJ_DIR>/bold2t1.dat`. If you parallelize
  across sessions of the same subject, ensure only one session runs
  `bbregister`; pass `-reg` to the others (the batch loop above does
  this by design).

---
