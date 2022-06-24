Now let's use the `SpEC` `ApplyObservers` executable on some volume data. 

### SpEC volume data

Volume data in `SpEC` usually refers to the spacetime metric (called $\psi_{ab}$ in `SpEC`) and its spacetime derivatives (stored in a variable called $\kappa_{abc}$ in `SpEC`. Volume data is dumped on the entire computational domain at some fixed times in the simulation (in our project, for example, I've dumped the volume data every $0.1 M$). 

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

### Running ApplyObservers

