### Running a `SpEC` simulation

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

Then, replace these values in the `Params.input` file. In the `Ev/DoMultipleRuns.input` file, change the resolutions that you would like to run under `Levs`, so for example
```
my $MinLev = 4;
my $MaxLev = 4;
```
 In `Ev/Evolution.input`, under `WallClock(Hours = 24;),`, add in the line

```FinalTime(FinalTime = __FinalTime__;),```

which will allow us to stop the evolution at some point after merger, since we don't really care about running the simulation long enough to collect the gravitational radiation at all of the radii. 

Then, in `Ev/DoMultipleRuns.input`, before `my $StartTime = 0;`, add in the line

```
my $FinalTime = FINAL_TIME;
```

choosing some final time `FINAL_TIME` that's after the predicted merger time (maybe the predicted merger time + 100 or so). In the same file, under the line `"__HoursToRun__" => $HoursToRun,`, add in the line

```
"__FinalTime__" => $FinalTime,
```

Repeat the procedure in the `Ev/DoMultipleRunsRingdown.input` and `Ev/EvolutionRingdown.input`

Next, we'll add the data dumping command. In `GrObservers.input`, right under `Observers=`, add in the lines

```
     Add(ObservationTrigger=EveryDeltaT(DeltaT=DELTA_T;
         TriggerIntervalBegin=VOLUME_DATA_START;
         TriggerIntervalEnd=VOLUME_DATA_END);
        Observers =  DumpTensors(Input=psi,kappa;);
    ),
```
replacing `DELTA_T` with how often you'd like to dump the data (for example `0.1` for every 0.1 M), `VOLUME_DATA_START` and `VOLUME_DATA_END` will be when you want to start dumping and end dumping the volume data (so a little before the merger time, and a little after the merger time). Repeat this process in `GrObserversRingdown.input`

Then, go back to your run directory (the one with `Params.input`, `Ev`, and `ID`), and do

`./StartJob.sh` to make the initial data and begin the evolution. 

To monitor your job in the queue in `rusty`, run 

`squeue -a -u your_username`

First, the initial data will be made in the `ID` and `ID/EvID` directories. Initial data corresponds to solving the Einstein Field Equations for a BBH system at t = 0, providing volume data for the spacetime metric at t = 0 that all of the Levs will be able to use. 

Then, `SpEC` will automatically start the evolution, making the directory `Lev4_AA` in the `Ev` directory. Then `Lev4_AB` will be made as the evolution continues, and so on until you get a `Lev4_Ringdown/Lev4_AA` directories and so on after which you'll have the value of the merger time in the `SpEC.out` file before `Lev4_Ringdown`. 

#### Tip: if you don't know what times you'd like to dump data for

If you don't think you have a good estimate for the merger time (if you want to observe around merger), try running a `Lev2` evolution first 
by setting
```
my $MinLev = 2;
my $MaxLev = 2;
```
to get a better estimate that you would from `ZeroEccParamsFromPN`. After that, look in the last segment that you have before `Lev2_Ringdown` and look at `Run/SpEC.out`. Look at the last `t=` line above the `Termination condition CommonHorizon`. For example, `t=1226.0`. This will give you the merger time, and you can use this to inform the DumpTensors times you choose. Then update the input files in the the `Ev` directory, set

```
my $MinLev = 4;
my $MaxLev = 4;
```
in `DoMultipleRuns.input`, and then run

`DoMultipleRuns -n -i -e SpEC`

which will make a `Lev4_AA` directory. Then go into the `Lev4_AA` directory, and so

`sbatch Submit.sh`

### Debugging a SpEC simulation

If your run has an error (let's say you can't find it in the queue), go into the last segment that was made (so `Lev2_AA` for example if it has just started and you got an error right away). Go into the `Run` directory, and see what one of the `Errors*.txt` files says, which should help you debug (or if not, contact the SXS Slack `SpEC` channel). Once you know what the issue is, make the necessary changes to the `*.input` files in the segment (inside `Lev*_*`). Then, get rid of the buggy `Run` with

`rm -r Run`

and submit the job restart with 

`sbatch Submit.sh`

### Getting finer data from a SpEC simulation

Let's say you have an existing simulation, but want data dumped more finely at some times. This can be achieved by re-running the segments (like "`Lev4_AF`" or "`Lev4_Ringdown/Lev4_AA`") containing the relevant data. You can see which physical times each segment corresponds to by looking at the `Run/SpEC.out` file to see the start and end times. 

Once you have selected a segment you'd like to re-run, rename the existing `Run` directory to `Run_Previous` (or something of your choosing) with `mv Run Run_Previous`. 

Then, repeat the procedure above with changing the `GrObservers.input`, `Evolution.input`,`DoMultipleRuns.input` (and corresponding `Ringdown` files if necessary) to the desired data dumping start and end times, and frequencies that you would like. The just do

`sbatch Submit.sh` 

to generate your new run for the segment

