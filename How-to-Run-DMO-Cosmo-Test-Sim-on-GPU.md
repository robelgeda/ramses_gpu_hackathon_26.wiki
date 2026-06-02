![alt](url)Here are the steps 

1. `module load nvhpc/25.5`
2. `cd` into `mini-ramses/bin`
3. compile code with `make NDIM=3 NPRE=4 GRAV=1 HYDRO=0 UNITS=COSMO COMPILER=NVHPC`
4. once the executable is created `ramses3d` move to your working directory
5. your working directory should have 3 ingredients: executable - `ramses3d`, namelist - `dmo.nml`, and initial conditions data -`ics_ramses` directory 
6. use the provided `dmo.nml` file below by running `./ramses3d dmo.nml` 

Make sure `ics_ramses` is in the same directory as `ramses3d` and `dmo.nml`! To get the ICs go to this google drive link: https://drive.google.com/drive/folders/1aSW7BNrd9EFe4LjvqKroDSVoqAr_LgjS?usp=sharing and download the tar file, you will have to untar it to get the `ics_ramses` directory. The file tree looks like this. The reason we need the `ics_ramses` directory is because N-body ICs can become quite massive for state-of-the-art simulations (10,000^3 particles is not uncommon) and it's non-trivial to generate the ICs as it requires early universe physics so we leave that to other folks. mini-ramses and ramses most commonly use the `grafic` file format so all the files in `ics_ramses` are grafic files. The files encode the positions and velocities of the dark matter particles. 

The `ics_ramses` directory i've provided in `ICs.tar` corresponds to a 128^3 particle simulation. It should run in under a minute on the GPU with AMR, it runs in a second on unigrid.

```
├── dmo.nml
├── ics_ramses
│   ├── ic_poscx
│   ├── ic_poscy
│   ├── ic_poscz
│   ├── ic_velcx
│   ├── ic_velcy
│   ├── ic_velcz
│   └── ramses.nml
└── ramses3d
```

The amr dmo.nml i've been using is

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
aout=1.0 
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

This runs a cosmological simulation of 128^3 dark matter particles in a box size of ~150 comoving Megaparsecs (which means by the end of the simulation the box width corresponds to 450 million light years today!). The duration of the simulation corresponds to 13 billion years too. The more particles you have the higher the resolution you can achieve in the structure that forms, similarly the smaller the box the higher resolution of structures you can resolve so the name of the game for research is always a compromise between box size and number of particles to simulate what you want. 

Credit Eric Moseley for this projected visualization of the matter in the box. You can see the cosmic web, for reference the size of the Milky Way galaxy is comparable to the size of a pixel in this image.

<img width="985" height="874" alt="Screenshot 2026-06-02 at 9 00 33 AM" src="https://github.com/user-attachments/assets/2039978f-2a99-4212-aafd-d5c7f9b255cb" />

Note: 3 lightyears is roughly 1 parsec
