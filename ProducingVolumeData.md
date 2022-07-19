Let's run our very own `SpEC` simulation with some chosen parameters to produce volume data. 

On `rusty` in your `ceph` data directory, first make a directory for your run, and then inside the directory, run

```PrepareID -t bbh2 -no-reduce-ecc```

This will generate files for the evolution, and include further instructions about running the simulation. First, you 
will need to choose parameters (spins and a mass ratio), and compute values of the initial orbital frequency (`Omega0`), the starting separation (`D0`), and the time derivative of the orbital separation (`adot`). Since we're mainly focused on the merger phase, I usually compute what these values should be in order to give seven cycles of evolution (the black holes go around 7 times), using 

```ZeroEccParamsFromPN --q MASS_RATIO --chiA SPIN_A_X,SPIN_A_Y,SPIN_A_Z --chiB SPIN_B_X,SPIN_B_Y,SPIN_B_Z --NOrbits 7```

So for example, if I wanted mass ratio q = 1 and spins of (0, 0, 0.1) and (0, 0, -0.1), I would do

```ZeroEccParamsFromPN --q 1 --chiA 0,0,0.1 --chiB 0,0,0.1 --NOrbits 7```

This will give you values of `Omega0`, `D0`, and `adot` to ensure that the simulation performs 7 cycles before merger (you can change `NOrbits` to be a different value, if you would like). 

This will also give you an estimated value of the merger time, but this won't be terribly accurate. 

Then, replace these values in the `Params.input` file. In the `Ev/DoMultipleRuns.input` file, change the resolutions that you would like to run under `Levs`. Initially, choose `2` for a low-resolution simulation so that we can compute the merger time more accurately. In `Ev/Evolution.input`, under `WallClock(Hours = 24;),`, add in the line

```FinalTime(FinalTime = __FinalTime__;),```

which will allow us to stop the evolution at some point after merger, since we don't really care about running the simulation long enough to collect the gravitational radiation at all of the radii. 

Then, in `Ev/DoMultipleRuns.input`, before `my $StartTime = 0;`, add in the line

```
my $FinalTime = FINAL_TIME;
```

choosing some final time `FINAL_TIME` that's after the predicted merger time (maybe the predicted merger time + 200 or so). In the same file, under the line `"__HoursToRun__" => $HoursToRun,`, add in the line

```
"__FinalTime__" => $FinalTime,
```

Repeat the procedure in the `DoMultipleRunsRingdown.input` and 
and run

`./StartJob.sh` to begin the evolution. 


To do: running a simulation

To do: editing for finer timesteps 
