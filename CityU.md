
This page is divided into 3 sections:
1. [Adjustments made from master](#Adjustments-made-from-master)
2. [How to add new scenarios](#How-to-add-new-scenarios)
3. ['Exporting' output to Matlab](#Exporting-output-to-Matlab)


# Adjustments made from master
The main extension from the master version is that 2 new simulation scenarios have been added, abbreviated as: se04_1_SAH and se04_2_SAH. Both are extensions of the single-adaptive-high scenario se04_SAH. Files describing parameter settings for these two scenarios can be found alongside those for other scenarios under the [inputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/inputs) subfolder.

* se04_1_SAH 

The # of virions transmitted at every contact is 3. All other parameters are the same as those in se04_SAH. 

* se04_2_SAH 

The # of virions transmitted at every contact is 20. All other parameters are the same as those in se04_SAH. 



# How to add new scenarios
To add a new scenario in the simulation,

### 1. Modify the script.
First we should come up with a (reasonable) name for the scenario. Afterwards, in [bindingavid_jobs_pc.R](https://github.com/jameshay218/antigenic_drift/blob/CityU/bindingavid/bindingavid_jobs_pc.R), we should edit the variables `param.filenames`, `param.inputFile`, and `param.types` and also add a new case in the flag.

![screenshot coming soon](-)

![screenshot coming soon](-)

![screenshot coming soon](-)

![screenshot coming soon](-)


### 2. Add a new parameter file whenever necessary.
Go to the [inputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/inputs) subfolder to add the corresponding file whose name you stated in `param.filenames`. Note that the first field of the parameter file needs to **match** the corresponding variable stated in `param.types`.

![screenshot coming soon](-)


### 3. Modify the 'outputs' subfolder.
Create a new subfolder under the [outputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/outputs) subfolder and name it with the name we came up with in step 1.

After following the above 3 steps, we're now set to simulate the new scenario!



# 'Exporting' output to Matlab
Simulation outputs will be fed as inputs for Matlab simulations as can be found in the repository [BindingAnal](https://github.com/hy39/BindingAnal).

Simulated results can be found in the [outputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/outputs) subfolder. Currently, we have not created other means of moving the outputs to Matlab other than manually copying the subfolder(s).

**Note:** remember to remove the '.' in the subfolder name when copying it to the [input](https://github.com/hy39/BindingAnal/tree/CityU/data/input/) folder in the BindingAnal repo.

![example screenshot](-)

