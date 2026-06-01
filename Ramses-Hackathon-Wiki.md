
Welcome to the ramses_gpu_hackathon_26 wiki!
Ramses Wikicurrently the default resolution is `1024^3` (`levelmax=10`), but I’d recommend `levelmax=8` (`256^3`) for rapid testing (shift `levelmin` by equal amount (e.g. `levelmin=6` for `sedov3d_amr`). 

## Useful links:

- Notes from last year's hackathon (useful links in there too!): https://github.com/robelgeda/ramses_gpu_hackathon_25
- GPU version ("`mini-ramses`"): https://bitbucket.org/rteyssie/mini-ramses/src/develop/
- Main `ramses` repo: https://github.com/ramses-organisation/ramses


## Installation and Running 
> **_NOTE:_**
For PU-NVIDIA Open Hackathon: We will have reserved GPU nodes on Della and Stellar beginning May 26 2026. Use the Slurm directive below to access these nodes: `#SBATCH --reservation=openhack`

Some useful information about using PU GPU can be found:

- https://github.com/PrincetonUniversity/gpu_programming_intro/tree/master/03_your_first_gpu_job
- https://researchcomputing.princeton.edu/support/knowledge-base/slurm#gpus


### Running test problems

Don’t forget, you need to load in nvhpc module first before compilation
`module load nvhpc/X`

compile using make according to instructions at the top of .nml file test problem
* → for sedov3d: `make NDIM=3 NPRE=4 HYDRO=1 COMPILER=NVHPC`
* → for coeur: `make NDIM=3 NPRE=4 HYDRO=1 GRAV=1 COMPILER=NVHPC UNITS=COEUR INIT=COEUR`

note: NPRE=4 sets single precision, if NPRE is not set, double precision is assumed and 1024^3 grids cannot fit in memory.

once executable has been built, running can be done with slurm. The slurm script below will be sufficient to run all 4 test problems with the above compilation. The namelist file will include params for amr vs unigrid and resolution.

```
#!/bin/bash -l
#SBATCH --job-name=sedov3d
#SBATCH --time=01:00:00
#SBATCH --mem-per-cpu=100G
#SBATCH --gres=gpu:1
#SBATCH --constraint=gpu80

module purge
module load nvhpc/25.5 #load in the nvhpc module

./ramses3d sedov3d_amr.nml > run.log
```



## Test Problems 

1. `sedov3d_amr`  - tests hydro + AMR

```
This namelist contains various input parameters for the sedov3d test.
Compile for the GPU using:
module load nvhpc/25.5
make NDIM=3 COMPILER=NVHPC HYDRO=1
Compile for the CPU using:
module load openmpi/gcc/4.1.8
make NDIM=3 MPI=1 HYDRO=1

&RUN_PARAMS
hydro=.true.
ncontrol=1
nrestart=0
nremap=0
nsubcycle=10*1
verbose=.false.
nsuperoct=2
verbose=.false.
/

&AMR_PARAMS
levelmin=8
levelmax=10
ngridmax=24000000
ncachemax=4000000
nexpand=1
boxlen=0.5
/

&INIT_PARAMS
nregion=2
region_type(1)='square'
region_type(2)='point'
x_center=0.5,0.0
y_center=0.5,0.0
z_center=0.5,0.0
length_x=10.0,1.0
length_y=10.0,1.0
length_z=10.0,1.0
exp_region=10.0,10.0
d_region=1.0,0.0
u_region=0.0,0.0
v_region=0.0,0.0
w_region=0.0,0.0
p_region=1e-5,0.4
/

&OUTPUT_PARAMS
tout=2e-3,2e-2,5e-2
/

&HYDRO_PARAMS
gamma=1.4
courant_factor=0.8
slope_type=1
riemann='llf'
/

&REFINE_PARAMS
interpol_var=0
interpol_type=0
err_grad_p=0.1
/
```

2. `sedov3d_unigrid`  - tests hydro

```
This namelist contains various input parameters for the sedov3d test.
Compile for the GPU using:
module load nvhpc/25.5
make NDIM=3 COMPILER=NVHPC HYDRO=1
Compile for the CPU using:
module load openmpi/gcc/4.1.8
make NDIM=3 MPI=1 HYDRO=1

&RUN_PARAMS
hydro=.true.
ncontrol=1
nrestart=0
nremap=0
nsubcycle=10*1
verbose=.false.
nstepmax=10
nsuperoct=2
/

&AMR_PARAMS
levelmin=10
levelmax=10
ngridmax=138000000
ncachemax=60000
nexpand=1
boxlen=0.5
/

&INIT_PARAMS
nregion=2
region_type(1)='square'
region_type(2)='point'
x_center=0.5,0.0
y_center=0.5,0.0
z_center=0.5,0.0
length_x=10.0,1.0
length_y=10.0,1.0
length_z=10.0,1.0
exp_region=10.0,10.0
d_region=1.0,0.0
u_region=0.0,0.0
v_region=0.0,0.0
w_region=0.0,0.0
p_region=1e-5,0.4
/

&OUTPUT_PARAMS
foutput=0
tout=1.0
/

&HYDRO_PARAMS
gamma=1.4
courant_factor=0.8
slope_type=1
riemann='llf'
/

&REFINE_PARAMS
interpol_var=0
interpol_type=0
err_grad_p=0.1
/
```

3. `coeur_amr`  -tests hydro + AMR + self-gravity

```
This is the RAMSES parameter file for 3D core collapse test.
Compile the code for the CPU with:
module load openmpi/gcc/4.1.8
make NDIM=3 MPI=1 GRAV=1 HYDRO=1 UNITS=COEUR INIT=COEUR
Compile the code for the GPU with:
module load nvhpc/25.5
make NDIM=3 COMPILER=NVHPC GRAV=1 HYDRO=1 UNITS=COEUR INIT=COEUR

&RUN_PARAMS 
hydro=.true.
poisson=.true.
ncontrol=1
nsubcycle=1,1,10*2,
nrestart=0
nsuperoct=0
verbose=.false.
/

&AMR_PARAMS
levelmin=7
levelmax=16
ngridmax=8000000
ncachemax=2000000
nexpand=10*6
boxlen=1.0
/

&INIT_PARAMS
/

&OUTPUT_PARAMS
delta_tout = 0.1
tend = 5.6
/

&HYDRO_PARAMS
gamma=1.6666667
courant_factor=0.8
slope_type=1
riemann='hllc'
/

&COOLING_PARAMS
isothermal=.true.
eos_type=3
eos_T2=4.29
eos_nH=1d10
eos_index=2.0
/

&REFINE_PARAMS
jeans_refine=10*6.
interpol_var=0
interpol_type=0
/

&POISSON_PARAMS
gravity_type=0
epsilon=1.d-4
fast_solver=.true.
/
```

4. `coeur_unigrid`  -tests hydro+ self-gravity

```
This is the RAMSES parameter file for 3D core collapse test.
Compile the code for the CPU with:
module load openmpi/gcc/4.1.8
make NDIM=3 MPI=1 GRAV=1 HYDRO=1 UNITS=COEUR INIT=COEUR
Compile the code for the GPU with:
module load nvhpc/25.5
make NDIM=3 COMPILER=NVHPC GRAV=1 HYDRO=1 UNITS=COEUR INIT=COEUR

&RUN_PARAMS 
hydro=.true.
poisson=.true.
ncontrol=1
nsubcycle=1,1,10*2,
nrestart=0
nsuperoct=0
verbose=.false.
/

&AMR_PARAMS
levelmin=8
levelmax=8
ngridmax=8000000
ncachemax=2000000
nexpand=10*6
boxlen=1.0
/

&INIT_PARAMS
/

&OUTPUT_PARAMS
delta_tout = 10.0
tend = 100.0
/

&HYDRO_PARAMS
gamma=1.6666667
courant_factor=0.8
slope_type=1
riemann='hllc'
/

&COOLING_PARAMS
isothermal=.true.
eos_type=3
eos_T2=4.29
eos_nH=1d10
eos_index=2.0
/

&REFINE_PARAMS
jeans_refine=10*6.
interpol_var=0
interpol_type=0
/

&POISSON_PARAMS
gravity_type=0
epsilon=1.d-4
fast_solver=.true.
/
```

5. Dark Matter Only - N-body Cosmological Simulation with Periodic Boundary Conditions

you need to compile with `make NDIM=3 GRAV=1 HYDRO=0 UNITS=COSMO COMPILER=NVHPC NPRE=4` to do a single precision cosmo simulation. Once compiled you can download the initial conditions directory `ics_ramses` which will contain the initial conditions for all the particles which is read in from the namelist file. 128^3 particle simulation on single precision should run in under a minute. 

```
This namelist performs a cosmological simulation with dark matter only.
You need a grafic file for the initial conditions. You can download one
easily by executing in the command line the following script:
./utils/scripts/load_cosmo_ic.sh
To compile the code with MPI, type in the command line:
make NDIM=3 MPI=1 UNITS=COSMO GRAV=1 HYDRO=0

&RUN_PARAMS
cosmo=.true.
pic=.true.
poisson=.true.
hydro=.false.
nrestart=0
nsubcycle=1,1,2
ncontrol=1
verbose=.false.
/

&OUTPUT_PARAMS
delta_aout=0.5
aend=1.0
/

&INIT_PARAMS
filetype='grafic'
initfile(1)='ics_ramses'
/

&AMR_PARAMS
levelmin=7
levelmax=15
ngridmax=3000000
npartmax=4000000
ncachemax=2000000
nexpand=1,
/

&POISSON_PARAMS
epsilon=1.d-4
/

&REFINE_PARAMS
m_refine=10*8.,
/
```

## List of profiling tools

* NVIDIA Nsight Systems -> Quick investigation of how long each kernel is taking 
* NVIDIA Nsight Compute -> Deep dive investigation of specific kernels (dramatically slows down the code, runs every kernel like 10 times to profile it)
* NVIDIA Nsight Copilot -> LLM tool in Nsight Compute that help digest the information







