## 0. Connect to the ICARUS machine
0. kinit $USER@FNAL.GOV
1. ssh $USER@icarusbuild01.fnal.gov

`icarusbuild01` is a physical server with real local space in `/scratch` unlike all other machines used by the collaboration `icarusgpvm0X` where X = 1..N. On these machines people use `/icarus/data` and `/icarus/app` but the space is small and you can crush the filesystem. We will be using `/scratch` on `icarusbuild01` machine.

## 1. Setup your workspace
2. Create a space under `/scratch/icarus/$USER`
3. Copy setup scripts: `scp -r /pnfs/icarus/persistent/users/kterao/setup /scratch/icarus/$USER/`
	
4. Modify setup/setup.sh script: EDITOR and MY_LARSOFT_VERSION to latest
5. `cd /scratch/icarus/$USER && source setup/setup.sh` will create a directory `mrbdev_vXX_YY_ZZ` depending on your larsoft version.

**Any time you connect to the machine, begin with `source /scratch/icarus/$USER/setup/setup.sh`.**

## 2. Setup `icaruscode`
6. `cd mrbdev_vXX_YY_ZZ`
7. `mrbsetenv`
8. `mrb g icaruscode`
9. Edit `srcs/icaruscode/ups/product_deps` to get the right versions of products (according to `ups active`)
