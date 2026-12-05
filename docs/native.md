# Native execution and resource reporting

Current setup: **native-component-smoke-verified**. FDS 6.11.2 vegetation-convection component smoke; not a full legacy WFDS spread adapter.

```sh
python automation/run_native.py --status
```
When a reviewed case and engine are available:

```sh
python automation/run_native.py --engine-root /path/to/pinned-engine --output results/native-001
```

The model-owned entry point uses administration's reviewed `automation/measure_native.py`
(`BURNAMENT_ADMIN_ROOT` can select that checkout). It records engine/executable/input
identities, wall and local process-tree CPU seconds, peak process RSS, declared
parameter dimensions and logical dataset/version counts. It preserves nonzero exits,
timeouts and missing expected outputs. Unknown effective defaults, GPU/remote costs,
training/preparation costs and transferred bytes remain unknown. Staged input size is
not the same as network transfer. Native runs are local ignored artifacts.

A successful smoke run does not establish model accuracy, a historical reconstruction
or eligibility for a leaderboard. `wfds` remains unranked until native outputs are
converted with a reviewed observation operator, accepted by administration and scored
on a locked matched analytics campaign. Smoke cases are different workloads and
must not be ranked against each other by their raw timing.

Report a reviewed run's `accounting` under `manifest.parameters.accounting` before
normalization/receipt creation; never alter an accepted bundle. The
[analytics accounting policy](https://burnament.github.io/analytics/efficiency/)
defines separate simplicity, compute, data and predictive skill-yield boards.
Declared-only command-line/namelist inventories cannot earn an effective-parameter
rank. Review and complete the defaults/learned-parameter inventory first.

Use [data_supply](https://burnament.github.io/data_supply/) for bounded common
inputs and source receipts. Keep future FIRED geometry and completed-fire VASE
properties in evaluation, apart from predictive inputs.

## Verified component scope

The local runtime is the official FDS 6.11.2 macOS release, selected as a vegetation component for this repository. Source is pinned to `8e4c2c4a479a37f42f6e1142ea6580f0eb64ac1b`. The publisher asset SHA-256 was verified as `12347ff8e083c9e60392ddd955d0251ac48621b294a84910e2113fbfe1469f61`. Only bundled runtime files were extracted into ignored `.local/engine/runtime`; the system installer and shell-profile edits were not executed.

`config/native-case.json` runs upstream `Verification/WUI/ground_vegetation_conv.fds` for 30 seconds with `OMP_NUM_THREADS=1`. The tested solver completed 1,861 timesteps and wrote the expected device CSV. Run `python automation/run_native.py --output results/NEW-ID` with the same pinned source/runtime layout. This heat-transfer case does not establish full legacy WFDS wildfire spread, native perimeters or historical predictive skill. [Sanitized receipt](https://github.com/Burnament/wfds/blob/main/evidence/native-smoke.json) stays unranked. Retain the NIST notice and review bundled dependencies separately.

## Optimization boundary

The verified vegetation-convection case has no growing wildfire perimeter output adapter. It is excluded from the spread/scaling search rather than assigning it fabricated area, speed or historical scores. A genuine wildfire configuration and observation operator are needed first.
