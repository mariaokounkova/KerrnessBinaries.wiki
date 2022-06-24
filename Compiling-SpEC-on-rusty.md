In order to produce visualizations, we are going to use the `ApplyObservers` executable in `SpEC`. `ApplyObservers` runs on volume data from a given simulation, and allows us to compute and output quantities in various formats. 

### Compiling `SpEC`

In order to compile the `SpEC` code on `rusty`, first follow the directions [on the SpEC wiki](https://github.com/sxs-collaboration/spec/wiki/New-to-SpEC) up to the `Build SpEC` section. Before configuring `SpEC`, copy over the configuration files for `rusty` (I haven't committed these to the main branch because the modules on `rusty` change quite often). 

```
cd $SPEC_HOME
cp /mnt/home/mokounkova/spec_main/configure .
cp /mnt/home/mokounkova/spec_main/Support/Perl/Machines.pm Support/Perl/Machines.pm
cp /mnt/home/mokounkova/spec_main/MakefileRules/Machines/Rusty_gcc.env /mnt/home/mokounkova/spec_main/MakefileRules/Machines
cp /mnt/home/mokounkova/spec_main/MakefileRules/Machines/Rusty_gcc.def /mnt/home/mokounkova/spec_main/MakefileRules/Machines
```

and then run

```
./configure
```

This should recognize the machine as `rusty`. In your home directory, create a `.SpEC` file, with the contents

```
UseMakeColors = yes;
EmailAddresses = YOUR_EMAIL;
MaxMakeThreads = 24;
TensorYlmDataBaseDir = ~/.TensorYlmDB;
```

replacing `YOUR_EMAIL` with your email address. 


On `rusty`, the best way to compile is with an interactive job. On the head node, run

```srun -p cca -N 1 -C ib --ntasks-per-node=24 -t 120 --pty /bin/bash```

this will provide you with a worker node, and you can use all 24 cores to compile `SpEC` using

```
cd $SPEC_HOME
make parallel
```

To ensure that `SpEC` was compile correctly, run the tests on the worker node using

```
make paralleltests
```

Finally, add the `SpEC` bin with all of the executables to your path into your `.bashrc` file 

```
source /mnt/home/YOUR_ACCOUNT/spec/MakefileRules/this_machine.env
PATH=$PATH:/mnt/home/YOUR_ACCOUNT/spec/Support/bin
```

replacing `YOUR_ACCOUNT` with your username on `rusty`.

Now, you should be able to access the `ApplyObservers` executable from the command line. 


