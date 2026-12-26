# Handover: Member 2 (Stage 6, then Stage 9 if the TA approves)

Name: ______________________

From Member 1, 2026-12-21. Stages 0 to 5 are done on Member 1's laptop. Your job is **Stage 6, pre-processing and segmentation**. You also review Member 3's Stage 7.

## 1. Get the project (about 30 minutes)

You already installed everything with `setup/`, so nothing needs to be installed again.

1. **Delete any old copy of the repository.** On 2026-12-21 the history was rewritten (D52); an old copy can't be pulled any more.
   ```bash
   rm -rf ~/cse429-coop-vision ~/cv_ws/src/coop_*     # only if they exist
   ```
2. **Clone and build:**
   ```bash
   git clone https://github.com/Mohamed-AhmedThe/vision-guided-coop-manipulation.git ~/cse429-coop-vision
   cd ~/cse429-coop-vision/cv_ws
   colcon build --symlink-install
   ```
3. **Update your terminal settings.** Your `.bashrc` still looks for the project in `~/cv_ws`. Run `setup/setup_windows.bat` once more from Windows (finished steps are skipped), or replace the block between `# >>> cse429 cv project >>>` and `# <<< cse429 cv project <<<` in `~/.bashrc` with the one in `setup/setup_wsl.sh`. Then open a new terminal and check:
   ```bash
   echo $GZ_SIM_RESOURCE_PATH          # must start with /home/<you>/cse429-coop-vision/cv_ws/src/coop_sim/models
   ros2 pkg prefix coop_vision         # must be inside ~/cse429-coop-vision
   ```

## 2. Get the dataset (4.7 GB)

The dataset is not in Git. You get only the development part (`dev_tune`, `dev_val`): the test part stays with Member 1 until Stage 11 (rule R2).

**Member 1 makes the file** (on Member 1's laptop, PNGs are already compressed, so no zip):
```bash
cd ~/cse429-coop-vision
tar -cf /mnt/c/Users/<windows-user>/Desktop/cse429_gt_dev.tar data/gt/manifest.csv data/gt/dev_tune data/gt/dev_val
```
**You copy it** to your Windows Downloads folder (USB drive or shared drive), then in WSL:
```bash
cd ~/cse429-coop-vision
tar -xf /mnt/c/Users/<windows-user>/Downloads/cse429_gt_dev.tar
ls data/gt/dev_tune | wc -l     # must be 210
ls data/gt/dev_val | wc -l      # must be 94
du -sh data/gt                  # about 4.7 GB
```
Then delete the `.tar` on Windows. Never commit `data/`.

## 3. Check that your laptop gives the same results (about 6 minutes)

```bash
cd ~/cse429-coop-vision
ros2 run coop_eval preflight
```
All 6 lines must say `PASS`. Send the output to Member 1 if one fails. Run it again before every long batch of trials (D50).

Then score the baseline once and compare with Member 1's numbers:
```bash
ros2 run coop_eval evaluate --pipeline configs/pipelines/baseline.yaml \
    --split dev_val --conditions nominal dim_1 noise_2 --out results/check_member2
```
The `detection_rate` values in `results/check_member2/metrics.csv` must equal those in `results/5_baseline_offline/metrics.csv`. Don't commit `check_member2`.

## 4. Read before you start

1. `docs/plan/stages/stage_06_preprocessing_segmentation.md`: your instructions, the test protocol and the "Done when" list.
2. `docs/weakness_list.md`: what Stage 5 measured. Stage 6 takes weaknesses **1 (blind in the dark), 4 (false detections in noise) and 5 (slow in strong noise)**, and helps with 2 and 3.
3. `docs/plan/README.md` section 3: fairness rules R1 to R8.
4. `docs/dataset.md` and `cv_ws/src/coop_eval/README.md`: the dataset and the scoring tools.
5. `docs/decisions.md`: D1 to D52. Every number in the project has its reason there.
6. `cv_ws/src/coop_vision/coop_vision/interfaces.py` and `baseline.py`: what a pipeline must do, and the baseline you change.

## 5. How to work

**Branch:** `stage-06-preprocessing` from `main`. Small branches like `stage-06/clahe` are fine. Merge by pull request; Member 3 reviews.

**One technique at a time (R1).** Each technique is the baseline with exactly one change:
- a class in `cv_ws/src/coop_vision/coop_vision/` (for example `s6_clahe.py`), usually a subclass of `BaselinePipeline` that changes the image before calling the baseline;
- one YAML in `configs/pipelines/`, for example `s6_clahe.yaml`: a copy of `baseline.yaml` with only `pipeline.class` and its params changed. **Keep the `controller` section exactly as in `baseline.yaml`.**
- a unit test in `cv_ws/src/coop_vision/test/`.

**Offline first (no simulation, minutes):**
```bash
# tune on dev_tune only
ros2 run coop_eval evaluate --pipeline configs/pipelines/s6_clahe.yaml --split dev_tune \
    --conditions nominal dim_1 dim_2 dim_3 noise_2 noise_3 --out results/6_clahe_tune
# decide on dev_val, all conditions
ros2 run coop_eval evaluate --pipeline configs/pipelines/s6_clahe.yaml --split dev_val \
    --conditions all --out results/6_clahe_offline
```
Compare with `results/5_baseline_offline/metrics.csv`, condition by condition. The `ms_*` columns are only right on an otherwise idle laptop.

**Then in the loop, only for promising techniques.** Same poses and seeds as the baseline (R6):
```bash
ros2 run coop_eval preflight
ros2 run coop_eval run_parallel --workers 2 --pipeline configs/pipelines/s6_clahe.yaml \
    --conditions nominal --seeds 0-4 --out results/6_clahe_nominal
ros2 run coop_eval run_parallel --workers 2 --pipeline configs/pipelines/s6_clahe.yaml \
    --conditions noise_2 dim_1 blur_2 blur_3 warm --seeds 0-2 --out results/6_clahe_degraded
ros2 run coop_eval run_parallel --workers 2 --pipeline configs/pipelines/s6_clahe.yaml \
    --conditions dim_2 --seeds 0 --out results/6_clahe_dim_2
```
These take hours: run them overnight, and not more than 2 workers on a laptop. An interrupted batch continues when you run the same command again. `run_parallel` stops by itself if something looks wrong; read its message before running again.

Compare with the baseline in one table:
```bash
ros2 run coop_eval headroom --trials results/6_clahe_* --oracle results/5_oracle_nominal \
    --offline results/6_clahe_offline --oracle-offline results/5_oracle_offline --out results/6_clahe_headroom
```

**Record every technique**, including rejected ones, in `results/technique_log.csv` (columns in the stage file). Member 3 writes to the same file: pull before you add your rows.

## 6. Rules that are easy to break

- **Never use the test split** (`--split test`, poses T*). The tools refuse it without `--final`; don't use `--final`.
- **Don't change anything outside `coop_vision` and `configs/pipelines/`.** The environment is frozen as `env-v1.1`. The runner marks the results `+modified` if it isn't; such results don't count.
- **Speed limits** (`configs/limits.yaml`) are the same for everyone (R4).
- **Every choice that changes results** (a threshold, a kernel size, the adopted techniques) gets a new line in `docs/decisions.md`. Never edit an old line.
- Your work isn't combined with Stage 7 here. That happens in Stage 10.

## 7. Stage 9 (learned detector)

Only if the TA approves it (T3 in `docs/decisions.md`, still open). Needs PyTorch: `setup_windows.bat --with-torch`. Read `docs/plan/stages/stage_09_learned_detector.md` then. Train on `dev_tune`, decide on `dev_val`, same as Stage 6.

## 8. Ask Member 1 when

- `preflight` fails, or your baseline numbers differ from `results/5_baseline_offline/`;
- a simulation hangs, or `run_parallel` stops with a problem;
- you think something in the environment is wrong (don't fix it yourself: it would need `[ENV CHANGE]` and a rerun of baseline and oracle).
