## Module Setup

### SLES 12

```
module purge
module load git git-lfs
module use /discover/swdev/jcsda/spack-stack/modulefiles
module load miniconda/3.9.7
module use -a /discover/nobackup/projects/gmao/advda/JediOpt/modulefiles/core/
module load jedi_bundle/sles12_skylab7
```

### SLES 15

```
module purge
module load git git-lfs
module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/swdev/jcsda/spack-stack/scu17/modulefiles
module use -a /discover/nobackup/projects/gmao/advda/JediOpt/modulefiles/core/
module load jedi_bundle/sles15_skylab7
```

## Generate build.yaml

To generate the `build.yaml` file, we need to make a directory and run
`jedi_bundle` alone. 

Note for these examples, we'll assume using Intel compilers and running on SLES 15.

```
mkdir jedi-work-Intel-SLES15
cd jedi-work-Intel-SLES15
jedi_bundle
```

## Update build.yaml for JEDI-GEOS

The `build.yaml` file from `jedi_bundle` is "generic" and we need to update it
to work for JEDI-GEOS. This is based on settings from both Ricardo and Clem. You
can find a set of examples in:
```
/discover/nobackup/mathomp4/JediBundle/build-yamls
```
on discover.

### Turn off soca

In `build.yaml`, turn off `soca` by commenting out its entry in the
`clone_options:bundles` section:

```yaml
clone_options:
  bundles:
  #- soca
  - iodaconv
  - saber
...
```

### Add gsibec

Next, add `gsibec` in the `clone_options:extra_repos` section:

```yaml
clone_options:
...
  extra_repos: [gsibec]
...
```

### Configuration Options

#### Custom Configure Options

We now have to add our options to the
`configure_options:custom_configure_options` section. This includes:

1. Setting `FV3_FORECAST_MODEL` to `GEOS`
2. Pointing to the GEOS install directory with `FV3_FORECAST_MODEL_ROOT`
3. Setting `FV3_PRECISION` to `DOUBLE`

```yaml
configure_options:
  custom_configure_options: '-DFV3_FORECAST_MODEL=GEOS -DFV3_FORECAST_MODEL_ROOT=/discover/nobackup/projects/gmao/SIteam/Models/GEOSgcm-v11.6.0-ss17-Intel/install-SLES15 -DFV3_PRECISION=DOUBLE'
```

NOTE 1. You will need to change `FV3_FORECAST_MODEL_ROOT` to point to your GEOS
install directory for the right compiler and OS.

NOTE 2. The `FV3_PRECISION` option is debatable. I think Clem has it set to
`DOUBLE` but that is sort of speculation

##### Location of GEOS Installations

We have four different installs of GEOSgcm v11.6.0 built with spack-stack 1.7 on
discover:

- Intel on SLES 12:
  `/discover/nobackup/projects/gmao/SIteam/Models/GEOSgcm-v11.6.0-ss17-Intel/install-SLES12`
- Intel on SLES 15:
  `/discover/nobackup/projects/gmao/SIteam/Models/GEOSgcm-v11.6.0-ss17-Intel/install-SLES15`
- GNU on SLES 12:
  `/discover/nobackup/projects/gmao/SIteam/Models/GEOSgcm-v11.6.0-ss17-GNU/install-SLES12`
- GNU on SLES 15:
  `/discover/nobackup/projects/gmao/SIteam/Models/GEOSgcm-v11.6.0-ss17-GNU/install-SLES15`

For more details, see [Building GEOSgcm with spack-stack](https://github.com/GEOS-ESM/GEOSgcm/wiki/Building-GEOSgcm-with-spack%E2%80%90stack).

#### Modules

Next, edit the `configure_options:modules` section to load the appropriate
module set. For our case

```yaml
configure_options:
...
  modules: intel-geos
```

We have two options here `intel-geos` and `gnu-geos`. Choose the one that
matches the compiler.

NOTE: You *must* add the `-geos`. The non-geos module sets do not have the
modules needed to link to the GEOS build. (See https://github.com/GEOS-ESM/jedi_bundle/pull/37)



#### Path to Build

Finally, we need to set the path to where we want the jedi-build to occur in
`configure_options:path_to_build`:

```yaml
configure_options:
...
  path_to_build: /gpfsm/dnb34/mathomp4/JediBundle/jedi-work-Intel-SLES15/geos-build-intel-release
```

#### Platform

You also need to make sure the `platform` is set correctly. For SLES 12:

```yaml
configure_options:
...
  platform: nccs_discover
```

and for SLES 15:

```yaml
configure_options:
...
  platform: nccs_discover_sles15
```


#### Number of cores for make

We can also set the number of cores used by the `jedi_bundle make` command with
the `make_options:cores_to_use_for_make` setting:

```yaml
make_options:
  cores_to_use_for_make: 24
```

## Clone

Next up we clone with:

```
jedi_bundle clone build.yaml
```

Of course, this *must* be done on a login node with internet access.

NOTE: Sometimes the NCCS route to GitHub can be painfully slow. As such, you might want to set:

```
export GITFLAGS='--filter=blob:none'
```

which will default the `git clone` step in `jedi_bundle clone` to uses [blobless clones](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/), which are usually much faster.

## Update branches in clone

We need to fix up the cloned branches to work with how Clem has
things set up. For this we need to:

1. Update `fv3-jedi` to the `feature/no_gfdl_forks_plus_messy_geos` branch
2. Update `fv3-jedi-lm` to the `feature/no_gfdl_forks_plus_messy_geos` branch
3. Turn off the clone of `fv3`

### Checkout branches

We need to go into each clone and checkout the `feature/no_gfdl_forks_plus_messy_geos` branch:

```
cd fv3-jedi
git checkout feature/no_gfdl_forks_plus_messy_geos
cd ../fv3-jedi-lm
git checkout feature/no_gfdl_forks_plus_messy_geos
cd ..
```

### Update CMakeLists.txt

Now, we update the `CMakeLists.txt` file in main directory. We need to comment
out the `ecbuild_bundle` line for `fv3` and update the `fv3-jedi` and
`fv3-jedi-lm` lines to point to the `feature/no_gfdl_forks_plus_messy_geos`
branch:

```cmake
ecbuild_bundle( PROJECT fv3           GIT "https://github.com/JCSDA/GFDL_atmos_cubed_sphere"       BRANCH release-stable UPDATE          )
ecbuild_bundle( PROJECT fv3-jedi-lm   GIT "https://github.com/JCSDA-internal/fv3-jedi-linearmodel" BRANCH develop        UPDATE          )
...
ecbuild_bundle( PROJECT fv3-jedi      GIT "https://github.com/JCSDA-internal/fv3-jedi"             BRANCH develop        UPDATE          )
```

to:

```cmake
#ecbuild_bundle( PROJECT fv3           GIT "https://github.com/JCSDA/GFDL_atmos_cubed_sphere"       BRANCH release-stable UPDATE          )
ecbuild_bundle( PROJECT fv3-jedi-lm   GIT "https://github.com/JCSDA-internal/fv3-jedi-linearmodel" BRANCH feature/no_gfdl_forks_plus_messy_geos        UPDATE          )
...
ecbuild_bundle( PROJECT fv3-jedi      GIT "https://github.com/JCSDA-internal/fv3-jedi"             BRANCH feature/no_gfdl_forks_plus_messy_geos        UPDATE          )
```

You can run:

```
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/CMakeLists.txt CMakeLists.txt
```
to do this for you.

### Manually update some subrepo CMake

In testing, I identified four CMakeLists.txt in oops and fv3-jedi that
need changing. In two of them, the main change is turning off any calls to
`oops_output_json_schema()`.

We also rename the `eta_echo.x` target in gsibec to not collide with the one in GEOSgcm (see https://github.com/GEOS-ESM/GMAO_Shared/issues/351 for more details)

The updates are:

```
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/fv3-jedi/src/fv3jedi/CMakeLists.txt fv3-jedi/src/fv3jedi/CMakeLists.txt
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/fv3-jedi/src/mains/CMakeLists.txt fv3-jedi/src/mains/CMakeLists.txt
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/oops/src/CMakeLists.txt oops/src/CMakeLists.txt
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/oops/qg/mains/CMakeLists.txt oops/qg/mains/CMakeLists.txt
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/gsibec/test/CMakeLists.txt gsibec/test/CMakeLists.txt
cp /gpfsm/dnb34/mathomp4/JediBundle/cmakefiles/gsibec/test/mains/CMakeLists.txt gsibec/test/mains/CMakeLists.txt
```


## Configure

Now we need to run:

```
jedi_bundle configure build.yaml
```

This is essentially the "cmake" command for `jedi_bundle`. Note that this
actually reaches out to the internet, so this must be done on a login node.

Also, *ANY* time you make any changes to any sub-repo, you must re-run this
on the login node.

## Get a compute node

We'll want to build on a compute node as it is faster than a login node and we
can use a lot more cores. For this example, I'm using a Milan SLES 15 node

```
interactive.py -N 1 -t 1:30:00 -A mil ...
```

Testing shows a build of `jedi_bundle` takes nearly an hour, so ask for enough time!

## Build

Now, on your compute node, first make sure you've loaded the right modules (see
above) and then build with:

```
jedi_bundle make build.yaml
```