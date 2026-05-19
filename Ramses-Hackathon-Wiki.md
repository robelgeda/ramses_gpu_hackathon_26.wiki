# Ramses Hackathon Wiki

Welcome to the ramses_gpu_hackathon_26 wiki!
Ramses Wikicurrently the default resolution is `1024^3` (`levelmax=10`), but I’d recommend `levelmax=8` (`256^3`) for rapid testing (shift `levelmin` by equal amount (e.g. `levelmin=6` for `sedov3d_amr`). 

## Useful links:

- Notes from last year's hackathon (useful links in there too!): https://github.com/robelgeda/ramses_gpu_hackathon_25

### Ramses Repo

- GPU version ("`mini-ramses`"): https://bitbucket.org/rteyssie/mini-ramses/src/develop/
- Main `ramses` repo: https://github.com/ramses-organisation/ramses


## Installation
You have to use the develop branch.

To compile: `make NDIM=3 COMPILER=NVHPC PATCH=../gpu`


## Running 
> **_NOTE:_**
For PU-NVIDIA Open Hackathon: We will have reserved GPU nodes on Della and Stellar beginning June 4 2025. Use the Slurm directive below to access these nodes: `#SBATCH --reservation=openhack`

Some useful information about using PU GPU can be found:

- https://github.com/PrincetonUniversity/gpu_programming_intro/tree/master/03_your_first_gpu_job
- https://researchcomputing.princeton.edu/support/knowledge-base/slurm#gpus

### To run on Della:
- You must log on `della-gpu`
- `module load nvhpc-hpcx-cuda12/25.5`
- cd bin
- `make NDIM=3 COMPILER=NVHPC PATCH=../gpu`
- cd ..
- `salloc --nodes=1 --ntasks=1 --time=01:00 --gres=gpu:1`
- Once on the compute node: `bin/ramses3d namelist/sedov3d.nml`


If you want to use openmp, do this:
salloc --nodes=1 --ntasks=48 --time=00:01:00 --gres=gpu:1
export OMP_NUM_THREADS=48
bin/ramses3d namelist/sedov3d.nml

### Run mni-ramses on stellar using gpu.
- You need to log on `stellar-amd`
- `module load nvhpc-hpcx-cuda12/25.5`
- `make NDIM=3 COMPILER=NVHPC PATCH=../gpu`
- `salloc --nodes=1 --ntasks=1 --time=00:01:00 --gres=gpu:1`
- `bin/ramses3d namelist/sedov3d.nml`

You can however compile the code with -gpu=cc70 and run directly on the V100 on stellar-vis1


### Setting CUDA device

To set the active CUDA device in Fortran, you can use the `cuda_set_device` function. This function is part of the CUDA Fortran runtime library, and it's used to select the specific GPU you want to use for calculations. Here's how you would use it: [1]
```
program main
    use cudaf
    implicit none

    integer :: device_id

    ! Set the active CUDA device
    device_id = 0  ! Example: Set device ID to 0 (the default)

    call cuda_set_device(device_id)

    ! ... rest of your code ...

end program main
```

**Explanation:**

- `use cudaf`: This line imports the CUDA Fortran module, which contains the interface for the `cuda_set_device` function.
- `implicit none`: This line ensures that all variables are explicitly declared.
- `integer :: device_id`: This declares an integer variable to hold the device ID.
- `device_id = 0`: This sets the device ID to 0. CUDA devices are numbered starting from 0. If you have multiple GPUs, you can select a different ID.
- `call cuda_set_device(device_id)`: This line calls the cuda_set_device function, passing the desired device ID as an argument. This sets the specified GPU as the active device for subsequent CUDA calls.
- `... rest of your code ...`: After setting the device, you can proceed with your CUDA Fortran code, which will now operate on the selected device. [2, 3, 4, 5]

AI responses may include mistakes.
[1] https://discuss.pytorch.org/t/how-to-change-the-default-device-of-gpu-device-ids-0/1041

[2] https://docs.nvidia.com/hpc-sdk/pgi-compilers/17.9/x86/cuda-fortran-prog-guide/index.htm

[3] https://faculty.washington.edu/rjl/classes/am583s2013/notes/fortran.html

[4] https://ppeetteerrsx.com/post/cuda/stylegan_cuda_kernels/

[5] https://wvuhpc.github.io/Modern-Fortran/31-CUDA-Fortran/index.html

With MPI
```
program cuda_mpi_example
    use mpi
    use cudafor
    implicit none
    integer :: ierr, rank, size
    integer :: device_id, num_devices
    call MPI_Init(ierr)
    call MPI_Comm_rank(MPI_COMM_WORLD, rank, ierr)
    call MPI_Comm_size(MPI_COMM_WORLD, size, ierr)
    ! Get the number of available CUDA devices
    call cudaGetDeviceCount(num_devices)
    ! Assign a device to each MPI process (wrap around if more processes than devices)
    device_id = mod(rank, num_devices)
    ! Set the CUDA device for this MPI process
    call cudaSetDevice(device_id)
    print *, 'MPI rank', rank, 'using CUDA device', device_id
    ! ... your CUDA Fortran code here ...
    call MPI_Finalize(ierr)
end program cuda_mpi_example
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

### Running test problems

Don’t forget, you need to load in nvhpc module first before compilation
`module load nvhpc/X`

compile using make according to instructions at the top of .nml file test problem
→ for sedov3d: `make NDIM=3 NPRE=4 HYDRO=1 COMPILER=NVHPC`
→ for coeur: `make NDIM=3 NPRE=4 HYDRO=1 GRAV=1 COMPILER=NVHPC UNITS=COEUR INIT=COEUR`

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

## List of profiling tools







