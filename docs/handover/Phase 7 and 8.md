# Handover: Member 3 (Stage 7, then Stage 8)

Name: ______________________

From Member 1, 2026-12-21. Stages 0 to 5 are done on Member 1's laptop. Your job is **Stage 7, feature estimation**, then **Stage 8, vision-based control**. You also review Member 2's Stage 6, and you lead Stage 10.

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
    --split dev_val --conditions nominal dim_1 blur_2 --out results/check_member3
```
The `detection_rate` values in `results/check_member3/metrics.csv` must equal those in `results/5_baseline_offline/metrics.csv`. Don't commit `check_member3`.

## 4. Read before you start

1. `docs/plan/stages/stage_07_feature_estimation.md`: your instructions and "Done when" list. The test protocol is in `stage_06_preprocessing_segmentation.md` ("The test protocol"): it is the same for Stages 6, 7 and 8.
2. `docs/weakness_list.md`: what Stage 5 measured. Stage 7 takes weaknesses **2 (loses the far rim under motion blur) and 3 (stops too close in weak light)**, and helps with 4 (hysteresis) and 6 (tracking).
3. `docs/plan/README.md` section 3: fairness rules R1 to R8.
4. `docs/dataset.md` and `cv_ws/src/coop_eval/README.md`: the dataset and the scoring tools.
5. `docs/decisions.md`: D1 to D52. Read **D42 and D43** carefully (below).
6. `cv_ws/src/coop_vision/coop_vision/`: `interfaces.py` (what a pipeline returns), `baseline.py` (the segmentation you build on), `baseline_controller.py` (the controller you change in Stage 8).

## 5. Facts you need for Stage 7

- **Build on the baseline segmentation, on purpose.** Don't wait for or copy Stage 6. The two are joined in Stage 10.
- **Where the robot must stop.** The grasp works only if the robot stops **0.135 to 0.145 m** from the rim (D42). The robot rolls about 5 mm after the stop command, so the oracle triggers at **0.1453 m** (D43, `configs/pipelines/oracle.yaml`). The baseline uses an area of 12,700 px² instead.
- **A distance-based stop already works in the controller:** `stop: {distance: 0.1453}` in the YAML uses `Measurement.distance`, `stop: {area: ...}` uses the area. Your pipeline only has to fill in `distance`.
- **Offline scoring already measures distance:** `distance_error_cm_median` and `_p95` in `metrics.csv` compare `Measurement.distance` with the true distance. `frames.csv.gz` has every frame (`true_distance`, `cx`, `area`, `distance`), which you need for measuring **lag** over time.
- **Camera and pipe sizes** are in `cv_ws/src/coop_sim/config/env_params.yaml`: image 1280×720, `hfov` 2.0944 rad (120°), so the focal length is f = 640 / tan(60°) ≈ 369.5 px. The pipe's outer radius is 0.025 m (rim diameter 0.05 m).
- **Filters need `reset()`.** Pipelines are created once per robot and reused across trials; clear every filter state in `reset()`.
- **Frame timing:** camera at 15 Hz; a command acts one frame (67 ms) after its image (D27). Use `stamp` (sim time), not the wall clock, in any filter.

## 6. How to work

**Branch:** `stage-07-feature-estimation` from `main` (later `stage-08-control`). Small branches like `stage-07/kalman` are fine. Merge by pull request; Member 2 reviews Stage 7, Member 1 reviews Stage 8.

**One technique at a time (R1).** Each technique is the baseline with exactly one change:
- a class in `cv_ws/src/coop_vision/coop_vision/` (for example `s7_kalman.py`), usually a subclass of `BaselinePipeline` that post-processes its `Measurement`;
- one YAML in `configs/pipelines/`, for example `s7_kalman.yaml`: a copy of `baseline.yaml` with only the pipeline changed. In Stage 7, change the controller only for the stop rule test (area against distance), and say so in the log.
- a unit test in `cv_ws/src/coop_vision/test/`.

**Offline first (no simulation, minutes):**
```bash
# tune on dev_tune only
ros2 run coop_eval evaluate --pipeline configs/pipelines/s7_kalman.yaml --split dev_tune \
    --conditions nominal dim_1 blur_2 blur_3 --out results/7_kalman_tune
# decide on dev_val, all conditions
ros2 run coop_eval evaluate --pipeline configs/pipelines/s7_kalman.yaml --split dev_val \
    --conditions all --out results/7_kalman_offline
```
Compare with `results/5_baseline_offline/metrics.csv`, condition by condition. The `ms_*` columns are only right on an otherwise idle laptop. Note: offline frames come from the oracle's drives, so a filter is never tested on its own robot's motion offline; the in-loop result decides.

**Then in the loop, only for promising techniques.** Same poses and seeds as the baseline (R6):
```bash
ros2 run coop_eval preflight
ros2 run coop_eval run_parallel --workers 2 --pipeline configs/pipelines/s7_kalman.yaml \
    --conditions nominal --seeds 0-4 --out results/7_kalman_nominal
ros2 run coop_eval run_parallel --workers 2 --pipeline configs/pipelines/s7_kalman.yaml \
    --conditions noise_2 dim_1 blur_2 blur_3 warm --seeds 0-2 --out results/7_kalman_degraded
```
These take hours: run them overnight, and not more than 2 workers on a laptop. An interrupted batch continues when you run the same command again. `run_parallel` stops by itself if something looks wrong; read its message before running again. `trials.csv` has the true stop distance of each robot: that is the in-loop stop distance error.

Compare with the baseline in one table:
```bash
ros2 run coop_eval headroom --trials results/7_kalman_* --oracle results/5_oracle_nominal \
    --offline results/7_kalman_offline --oracle-offline results/5_oracle_offline --out results/7_kalman_headroom
```

**Record every technique**, including rejected ones, in `results/technique_log.csv` (columns in the Stage 6 file). Member 2 writes to the same file: pull before you add your rows.

## 7. Stage 8 after Stage 7

Start only when Stage 7's winners are chosen and logged in `docs/decisions.md`. Read `docs/plan/stages/stage_08_vision_based_control.md`. Each variant is "baseline controller + your Stage 7 estimators" with one change. Two things from Stage 5 to know:
- In nominal light the baseline already drives at the speed limits (`configs/limits.yaml`, R4), so Phase 2 can't get faster there. The room is in Phase 1 (21 s on average) and in degraded light.
- The task clips every command to the limits; check the logged commands anyway (a "Done when" item).

Member 1 runs the long Stage 8 batches if your laptop is busy: agree on it beforehand.

## 8. Rules that are easy to break

- **Never use the test split** (`--split test`, poses T*). The tools refuse it without `--final`; don't use `--final`.
- **Don't change anything outside `coop_vision` and `configs/pipelines/`.** The environment is frozen as `env-v1.1`. The runner marks the results `+modified` if it isn't; such results don't count.
- **Every filter adds lag: report it** for every filter (a "Done when" item).
- **Every choice that changes results** (a gain, a model fit, the adopted estimators) gets a new line in `docs/decisions.md`. Never edit an old line.

## 9. Ask Member 1 when

- `preflight` fails, or your baseline numbers differ from `results/5_baseline_offline/`;
- a simulation hangs, or `run_parallel` stops with a problem;
- you think something in the environment is wrong (don't fix it yourself: it would need `[ENV CHANGE]` and a rerun of baseline and oracle).
