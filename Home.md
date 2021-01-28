# UMCCR's AWS Parallel Cluster <!-- omit in toc -->
Welcome to the AWS Parallel Cluster wiki!

- [Getting started](#getting-started)
- [Running parallel cluster](#running-parallel-cluster)
  - [Activate your conda env](#activate-your-conda-env)
  - [Ensure you're logged into aws](#ensure-youre-logged-into-aws)
  - [Start your cluster](#start-your-cluster)
- [Staging Data](#staging-data)
- [Partitions Overview](#partitions-overview)
- [Using slurm](#using-slurm)
- [Using toil](#using-toil)
- [Using cromwell](#using-cromwell)
- [Installing new software on the cluster](#installing-new-software-on-the-cluster)
- [Walkthroughs](#walkthroughs)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Contributions](#contributions)
- [Useful links](#useful-links)

## Getting started

You will need to go to the [releases page][releases_page] to download the latest version.  

Head to the [installation page][installation_page] for more information on prerequisites, installing parallel cluster.

## Running parallel cluster

### Activate your conda env

```shell
conda activate pcluster
```

### Ensure you're logged into aws

```shell
aws sts get-caller-identity
```

Check the account value is as expected.   

### Start your cluster

Use the `--no-rollback` to ensure you can debug any issues with your first cluster.  

```shell
start_cluster.py \
  --cluster-name=my-first-cluster \
  --file-system-type=efs \
  --no-rollback
```

This may take around 20 minutes to complete

Head to our [parameter options page][parameter_options_page] for more information

## Staging Data

Unlike in a HPC environment, your input data is likely not available on disk.    
In most cases you will need to 'stage' your data such that is accessible by all nodes.  

Head to the [shared file system page][shared_file_system_page] for more information on data staging.

## Partitions Overview

There are four partitions to select from, `compute`, `copy`, `compute-long`, `copy-long`.  Those with
`-long` suffixes are 'on-demand' instances whilst the others are 'spot' instances.  We recommend using `-long` only for
long running jobs that cannot be restarted.  

Head to the [partitions page][partitions_page] for more information.  

## Using slurm

Slurm is a HPCphiles' bread and butter. You can use slurm on AWS Parallel Cluster too!  

Head to the [slurm page][slurm_page] for more information on using slurm on AWS.

## Using toil

Toil is a maintained HPC/AWS compatible execution engine for CWL. 
It integrates with slurm to submit batch jobs to complete a workflow step.

Head to the [toil page][toil_page] for more information on running your CWL workflow through toil.  

## Using cromwell 
:construction: : Currently being worked on

Cromwell is also running on AWS through an integrated slurm backend.  Cromwell can execute WDL workflows and submit slurm 
jobs to complete workflow steps.  

Head to the cromwell page for more information on running your WDL workflow through cromwell.  

## Installing new software on the cluster

You have sudo permissions. You can install anything.  
Docker and conda have been setup for you which I would encourage you to use.

## Walkthroughs

Head to our walkthroughs page for details guides for running workflow languages through AWS Parallel cluster.  

We have walkthroughs in:
  * CWL
    * [gridss-purple-linx][gridss_purple_linx_walkthrough]
  * WDL
    * [haplotype-caller][haplotype_caller_walkthrough]
  * bcbio-nextgen
    * [basic-exome][bcbio_nextgen_basic_exome_walkthrough]

## Troubleshooting

This is still very much a process in development. Please see our [troubleshooting page][troubleshooting_page] for more information.  

## Development

For understanding this repo in greater detail head to the [development page][development_page] for some lovely diagrams.

## Contributions

Our [projects board][projects_board_link] will guide you on what more needs to be done.

## Useful links

[AWS Parallel Cluster git repo][aws_parallel_cluster_git_repo]  

[Slurm][slurm_home]

[Toil][toil_home]

[Cromwell][cromwell_home]


[releases_page]: https://github.com/umccr/aws_parallel_cluster/releases
[installation_page]: Installation
[parameter_options_page]: ParameterOptions
[shared_file_system_page]: SharedFileSystems
[partitions_page]: Partitions
[slurm_page]: Slurm
[toil_page]: Toil
[troubleshooting_page]: TroubleShooting
[aws_parallel_cluster_git_repo]: https://github.com/aws/aws-parallelcluster
[slurm_home]: https://slurm.schedmd.com/sbatch.html
[toil_home]: https://toil.readthedocs.io/en/latest/
[cromwell_home]: https://cromwell.readthedocs.io/en/stable/
[gridss_purple_linx_walkthrough]: GridssPurpleLinx
[haplotype_caller_walkthrough]: HaplotypeCaller
[bcbio_nextgen_basic_exome_walkthrough]: BcbioNextgen
[development_page]: Development.md
[projects_board_link]: https://github.com/umccr/aws_parallel_cluster/projects/1