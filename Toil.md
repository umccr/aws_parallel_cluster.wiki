# Toil <!-- omit in toc -->

> This guide assumes that you have read through the [shared file systems page][shared_file_systems_page] 
> and the [slurm page][slurm_page]. You may wish to also read through the official [toil docs][toil_docs] for more information.  

- [Create toil directories on the sfs](#create-toil-directories-on-the-sfs)
- [Activate env](#activate-env)
- [Running TOIL](#running-toil)

In order to save the variables initialised below throughout your shell, you should complete the following through a [screen][screen_docs]

## Create toil directories on the sfs
> Create the following directories in your shared filesystem mount (probably /efs) but could also be /fsx.
> Your 'SHARED_DIR' environment variable should be set from your ~/.bashrc

```bash
TOIL_JOB_STORE="${SHARED_DIR}/toil/job-store"
TOIL_WORKDIR="${SHARED_DIR}/toil/workdir"
TOIL_TMPDIR="${SHARED_DIR}/toil/tmpdir"
TOIL_LOG_DIR="${SHARED_DIR}/toil/logs"
TOIL_OUTPUTS="${SHARED_DIR}/toil/outputs"
```

```bash
mkdir -p "${TOIL_JOB_STORE}"
mkdir -p "${TOIL_WORKDIR}"
mkdir -p "${TOIL_TMPDIR}"
mkdir -p "${TOIL_LOG_DIR}"
mkdir -p "${TOIL_OUTPUTS}"
```

## Activate env

You must activate the conda env first, since `conda activate` doesn't work in a non-interactive shell.
By default, environment variables are inherited into an sbatch job.

```shell
conda activate toil
```

## Running TOIL

> %j represents the job id

```bash
sbatch --job-name "<name-of-my-workflow>" \
  --output "${TOIL_LOG_DIR}/toil.%j.log" \
  --error "${TOIL_LOG_DIR}/toil.%j.log" \
  --partition "copy-long" \
  --no-requeue \
  --wrap "\
    toil-cwl-runner \
      --jobStore \"${TOIL_JOB_STORE}/\${SLURM_JOB_ID}.log\" \
      --workDir \"${TOIL_WORKDIR}\" \
      --outdir \"${TOIL_OUTPUTS}\" \
      --writeLogs \"${TOIL_LOG_DIR}\" \
      --batchSystem slurm \
      --disableCaching true \
      --cleanWorkDir=onSuccess \
      \"my-cwl-tool.cwl\" \
      \"my-cwl-tool.input.yaml\""
```


[shared_file_systems_page]: SharedFileSystems
[slurm_page]: Slurm
[toil_docs]: https://toil.readthedocs.io/en/latest/
[screen_docs]: https://www.gnu.org/software/screen/manual/screen.html