# yProv4WFs with Cylc 8.6.3

This guide covers the `feat/cylc-provenance-integration` branch. Its scheduler integration targets Cylc 8.6.3. The older Cylc 8.4.x / yProv4WFs 0.0.8 instructions do not apply to this branch.

## Install and connect the scheduler

Use a dedicated environment. For example, with Conda:

```bash
conda create -n cylc-yprov python=3.11 pip
conda activate cylc-yprov
python -m pip install "cylc-flow==8.6.3"

git clone --branch feat/cylc-provenance-integration --single-branch https://github.com/HPCI-Lab/yProv4WFs.git
cd yProv4WFs
python -m pip install -e .
python -m pip show cylc-flow yprov4wfs
```

This installs the branch code, not just the published `yprov4wfs` package. Use the same environment for Cylc and yProv4WFs.

The integration currently requires one change to Cylc's installed `scheduler_cli.py`. Locate the file in the active environment:

```bash
python -c "import cylc.flow.scheduler_cli as m; print(m.__file__)"
```

Back up that file, then replace this Cylc 8.6.3 import block:

```python
from cylc.flow.scheduler import (
    Scheduler,
    SchedulerError,
)
```

with:

```python
from yprov4wfs.yProv4WFs_cylc.yprov4wfs_Cylc import (
    Scheduler,
    SchedulerError,
)
```

Only change this import; leave the rest of `scheduler_cli.py` unchanged. Recheck the import if you reinstall or upgrade Cylc, because that can replace the edited file. This scheduler replacement is specific to the Cylc version above; use a matching compatibility branch for other versions.

## Declare task inputs and outputs

Add `yprov_inputs` and `yprov_outputs` under a task's `meta` section in `flow.cylc`. For example:

```ini
[runtime]
    [[process_data]]
        script = python process.py /data/input.nc /data/output.nc
        [[[meta]]]
            yprov_inputs = /data/input.nc
            yprov_outputs = /data/output.nc
```

Use the paths from the real task, replacing the example paths above. Multiple paths can be comma-separated. Variables such as `${DATA_DIR}` can be used if they are available from the scheduler environment or the task's configured environment. Unresolved variables and shell expressions are skipped with a warning.

These declarations tell yProv4WFs which files to inspect; they do not automatically discover every file a task reads or writes. Missing files in these declarations are omitted when a snapshot is built. Directory paths are traversed recursively, so prefer explicit file paths when possible to avoid attributing unrelated files to a task. The scheduler also records the task job script as an output entity.

## Run and find the provenance

Run the workflow with the usual Cylc commands, for example `cylc vip` from the workflow source directory. The provenance is written to:

```text
~/cylc-run/<workflow-id>/yprov4wfs.json
```

The exact run directory can vary with the Cylc installation and workflow ID. Check the scheduler log for `yProv4WFs wrote ... provenance JSON` to find the path used by a particular run.

The scheduler saves an initial snapshot and updates the same JSON file during execution when task state changes, subject to a 120-second minimum interval between ordinary snapshots. Intermediate updates reuse cached task provenance and the workflow graph; changed tasks are rebuilt. On normal completion or a graceful stop, a final snapshot rebuilds the complete provenance representation. An abrupt termination, such as `SIGKILL`, may prevent that final snapshot.
