## 0. Connect to the ICARUS machine
To access the Fermilab machine, we use [kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)).

0. kinit $USER@FNAL.GOV
1. ssh $USER@icarusbuild01.fnal.gov

`icarusbuild01` is a physical server with real local space in `/scratch` unlike all other machines used by the collaboration `icarusgpvm0X` where X = 1..N. On these machines people use `/icarus/data` and `/icarus/app` but the space is small and you can crush the filesystem. We will be using `/scratch` on `icarusbuild01` machine.

## 1. Setup your workspace
2. Create a space under `/scratch/icarus/$USER`
3. Copy setup scripts: `scp -r /pnfs/icarus/persistent/users/kterao/setup /scratch/icarus/$USER/`
	
4. Modify setup/setup.sh script: EDITOR and MY_LARSOFT_VERSION to latest
5. `cd /scratch/icarus/$USER && source setup/setup.sh` will create a directory `mrbdev_vXX_YY_ZZ` depending on your larsoft version. This is the top directory of your local software development area. You can access this directory and some related important directories by the following shell environment variables:
  * `$MRB_TOP` ... `mrbdev_vXX_YY_ZZ` directory
  * `$MRB_BUILDDIR` ... the build directory, `mrbdev_vXX_YY_ZZ/build*` that will be created upon attempt to build the local installation. Useful for `make --directory=$MRB_BUILDDIR` to initiate the local build.
  * `$MRB_INSTALL` ... the install directory, `mrbdev_vXX_YY_ZZ/localProducts*` that you will need to `tar` for the grid job submission.
These shell environment variables are set upon `mrbsetenv`. **Any time you connect to the machine, begin with `source /scratch/icarus/$USER/setup/setup.sh`.** Then you might do `mrbsetenv` for completion.

## 2. Setup `icaruscode`
6. `cd $MRB_TOP/srcs`
7. `mrb g icaruscode`

