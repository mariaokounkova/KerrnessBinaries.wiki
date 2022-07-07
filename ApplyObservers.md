Now let's use the `SpEC` `ApplyObservers` executable on some volume data. 

### SpEC volume data

Volume data in `SpEC` usually refers to the spacetime metric (called `psi` in `SpEC`) and its spacetime derivatives (stored in a variable called `kappa` in `SpEC`. Volume data is dumped on the entire computational domain at some fixed times in the simulation (in our project, for example, I've dumped the volume data every 0.1 M). 

For example, on `rusty`, there's volume data for a segment of a simulation in 

```
/mnt/ceph/users/mokounkova/Kerrness_0p0_0p0_q1/Ev/Lev4_AH/Run
```

The files `Vars_**` refer to the volume data on various subdomains (for example, `SphereA0` is the spherical subdomain around the horizon of black hole A, while `SphereC*` refers to subdomains further out). 

For a general `SpEC` run, see

```
/mnt/ceph/users/mokounkova/Kerrness_0p0_0p0_q1/Ev
```

In `SpEC`, we run a simulation at various numerical resolutions to check that our errors decrease with resolution. `Lev2` refers to the simulation with the lowest resolution, whereas `Lev4` is the highest resolution simulation.

A simulation is broken up into segments of the form `Lev4_AA`, `Lev4_AB`, etc. Each one is usually a part of a simulation that's been run for 24 hours on the cluster, and then a new segment is submitted to the cluster. `Lev4_Ringdown/Lev4_AA`, etc. contains the ringdown portion of the simulation, which is separated as the computational domain for two black holes vs one black hole is quite different. 

Since the simulation is broken into segments, we need to run `ApplyObservers` on each of the segments in a simulation (for example, each of the `Lev4_*` segments for the highest-resolution simulation). 

For our project, there's volume data in the directories
```
/mnt/ceph/users/mokounkova/Kerrness_0p0_0p0_q1
/mnt/ceph/users/mokounkova/Kerrness_0p0_0p0_q2
/mnt/ceph/users/mokounkova/Kerrness_0p1_0p1_q1
/mnt/ceph/users/mokounkova/Kerrness_0p1_0m1_q1
/mnt/ceph/users/mokounkova/Kerrness_0p6_0p6_q1
/mnt/ceph/users/mokounkova/Kerrness_0p6_0m6_q1
```

where the format for each is `Kerrness_SPIN1_SPIN2_qMASSRATIO`, where all spins are along the z-axis (normal to the orbital plane). For example, `Kerrness_0p0_0p0_q2` has black holes with spins 0.0z, 0.0z (both non-spinning) and a mass-ratio of 2 between the black holes. Meanwhile, `Kerrness_0p1_0m1_q1` has black holes with spins 0.1z, -0.1z (one spin up and the other spin down, both with magnitude 0.1) and a mass-ratio of 1 between the black holes. **note that you do not need to copy these files into your directory - we will tell the ApplyObservers script where to find the data**

### Running ApplyObservers (an example)

In order to run `ApplyObservers` we need input files, which are available in the project repository `KerrnessBinaries` (the very repository you're reading documentation for right now!). On `rusty` in your home directory, run 

```
git clone git@github.com:mariaokounkova/KerrnessBinaries.git
```

There are some example `ApplyObservers` scripts in `KerrnessBinaries/ApplyObserversExample` 

To use them, first copy them over to a directory on `rusty` in the `ceph` data storage area (this is where large datasets, include the data for the visualizations go). For example, mine is 

```
/mnt/ceph/users/mokounkova
```

and yours will be 

```
/mnt/ceph/users/your_username
```

Then, copy over the `ApplyObserversExample` into your ceph data storage area using
 
```
rsync -r /mnt/home/your_username /mnt/ceph/users/your_username
```

The `ApplyObserversExample` directory contains 3 files:

1. `ApplyObservers.input` - this is the input file which will tell `ApplyObservers` what quantities to compute
2. `run_script` - this is a script where you specify which data you would like to run `ApplyObservers` on and run it
3. `Submit.sh` - if you would like to submit this process as a job on `rusty`. 

In order to use these files, first modify the `DATA_HOME` variable in `run_script` to point to the directory that contains the volume data. Then, on an interactive (worker) node, you can run 

```
./run_script X
```

where `X` is the resolution level you would like to run on (be sure there's an actual simulation!) 

if you would like to submit this as a job on `rusty` instead, run 

```
sbatch Submit.sh
```

To monitor the run, look at the `SpEC.stdout` file (or the output in the terminal if you're using an interactive node). 

At the end, you should obtain a directory called `Observation_*` which contains `DataVtk.pvd` file and a `DataVtk` directory that you can now copy over to your laptop to use with Paraview! 

### ApplyObservers: next steps 

In order to fully see what `ApplyObservers` is doing, look at the documentation string [in the SpEC code](https://sxs-test.black-holes.org/doxygen/ApplyObserversWork_8cpp_source.html) starting on line 104. Here you will see all of the arguments. In `run_script`, you will see that the command being called takes the form

```
$MPIRUN ApplyObservers -t psi,kappa -r 11,122 -d 4,4 -v -s 2 -dir "${DATA_HOME}/Ev/${dir}/Run" -domaininput "GrDomain.input" ApplyObservers.input
```

Look through the doc string to understand what this command is doing, and modify some of the arguments (for example `-s` if you would like). 

To modify what's actually being observed / what data gets dumped, change `ApplyObservers.input` - for example, you can observe the Shift, or any of [these](https://sxs-test.black-holes.org/doxygen/classDataBoxAdders_1_1Add3Plus1ItemsFromGhPsi.html) and [these](https://sxs-test.black-holes.org/doxygen/classDataBoxAdders_1_1Add3Plus1ItemsFromGhPsiKappa.html) functions of the spacetime metric that are added by `Add3Plus1ItemsFromGhPsiKappa`. 

To see what we'll be computing for non-linearities, see `KerrnessObservers/ApplyObservers.input`

### Making Animations in Paraview

When working with Paraview, it's always good to "save your state" using File > Save State. This will save a .pvsm file that you can re-open later for your Paraview "work state". 

To make animations in Paraview, we first need to save data to images and then combine them with ffmpeg. To make sure that all of our images have the same size, do 

Tools > Lock View Size Custom (I usually pick 600 x 600 or something similar)

Next, do File > Save Animation, and pick a directory where a collection of .png files will be stored (I usually make a directory for each set of .png files). So for example, I'll choose "Speciality" as my file name, and Paraview will save a bunch of files like "Speciality0001.png", "Speciality0002.png" etc

Then, you can pick your image resolution (just make sure that both of these numbers are even!) and compression level for the images. 

Once you have your set of images, you can animate them! First, we need ffmpeg, a command-line program that will stitch the images together. ffmpeg can be downloaded and installed [here](https://ffmpeg.org/) and then run from the command line. 

In the directory with the images, you can use the `KerrnessBinaries/Animate` script, which runs ffmpeg as

```~/ffmpeg -i FILE_NAME.%4d.png -vf fps=60 -pix_fmt yuv420p MOVIE_NAME.mp4```

where `FILE_NAME` is the files like "Speciality" above. 







