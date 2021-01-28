# Installation <!-- omit in toc -->

- [Prerequisites](#prerequisites)
- [Update conda](#update-conda)
- [Download/install via a release](#downloadinstall-via-a-release)
- [Download/install from git source](#downloadinstall-from-git-source)
- [Setting up your ssm shortcut](#setting-up-your-ssm-shortcut)

## Prerequisites

You must have [conda][miniconda] and [jq][jq_installation_page] before continuing.

Please ensure that you've [configured your aws account][configure_aws_account], and installed 
the [aws session manager plugin][aws_session_manager_plugin]

* MacOS users: 
   * Must have [`brew`][brew_home] installed
   * Must have [`coreutils`][coreutils_home] installed (via brew)  
      * This ensures `greadlink` is installed and is required in the `install.sh` script for MacOS users.
   
* Windows users 
   * Must be on Windows 10 with [`WSL2`][wsl2_home] installed (on Ubuntu).
  
* Linux users
   * No additional prerequisites required. You've suffered for long enough. 

## Update conda
Ensure your base conda env is up to date before continuing

```shell
# Make sure conda is at the latest version
conda update --name base conda
```

## Download/install via a release

Head to the [releases page][releases_page] to download the latest release.

You can also run the following command assuming you are downloading the latest version

```bash
( \
  cd "$(mktemp -d)" && \
  wget "https://github.com/umccr/aws_parallel_cluster/releases/download/latest/release-latest.zip" && \
  unzip "release-latest" && \
  bash "release-latest/install.sh" \ 
)
```

## Download/install from git source 
> Not recommended :construction:
> At the moment, we don't have a clear way for determining what ami should be 'latest'.
> If you want to access immediate changes to your env, please checkout our development page

You can also clone this github directory and checkout out the latest tag and run the installation script

```shell
git clone https://github.com/umccr/aws_parallel_cluster
git checkout latest
./install.sh
```

## Setting up your ssm shortcut

This SSM shell function should be added to your `.bashrc` or equivalent:

```shell
ssm() {
    aws ssm start-session \
      --target "$1" \
      --document-name AWS-StartInteractiveCommand \
      --parameters command="sudo su - ec2-user"
}
```

So that logging into the instances becomes:

```bash
$ ssm i-XXXXXXXXXXXXX
```

> This is only possible since AmazonSSMManagedInstanceCore is set by default as an 
> additional policy in your parallel cluster config and the ssm service is started in the ami builder.


[jq_installation_page]: https://stedolan.github.io/jq/download/
[miniconda]: https://docs.conda.io/en/latest/miniconda.html
[configure_aws_account]: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html
[aws_session_manager_plugin]: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html
[releases_page]: https://github.com/umccr/aws_parallel_cluster/releases
[coreutils_home]: https://formulae.brew.sh/formula/coreutils
[brew_home]: https://brew.sh/
[wsl2_home]: https://docs.microsoft.com/en-us/windows/wsl/install-win10