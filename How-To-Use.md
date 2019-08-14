
This page is divided into 3 sections:

1. [Running scripts](https://github.com/jameshay218/antigenic_drift/wiki/How-To-Use#running-scripts)

2. ['Exporting' to Matlab](https://github.com/jameshay218/antigenic_drift/wiki/How-To-Use#exporting-output-to-Matlab)

3. [How to add new scenarios](https://github.com/jameshay218/antigenic_drift/wiki/How-To-Use#how-to-add-new-scenarios)



# Running scripts

Simulations are primarily run with the script [`bindingavid/bindingavid_jobs_pc.R`](https://github.com/jameshay218/antigenic_drift/blob/CityU/bindingavid/bindingavid_jobs_pc.R).

Before running the script, there are several things to note for the script to run smoothly.

* Check the working directory.
<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/workdir.png" height="40">
</p>

* The script uses array indexing in assigning input variables, so make sure that your desired files are at the correct index position and that specified files exist in the [**inputs**](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/inputs) folder.
<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/inputVars.png" height="250">
</p>

* Verify that variable names in the script and the input parameter file match. 
<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/matchingVarNames.png" height="400">
</p>

* Make sure that an output subfolder with a matching name also exists.
<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/outFolder.png" height="150">
</p>





***

# 'Exporting' output to Matlab
Simulation outputs are meant to be inputs for Matlab simulations as can be found in the repository [**BindingAnal**](https://github.com/hy39/BindingAnal).

Simulated results can be found in the [**outputs**](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/outputs) folder. Currently, we do not have other means of moving the outputs to Matlab other than manually copying the subfolder(s).

**Note:** remember to remove the '.' in the subfolder name when copying it to the [**input**](https://github.com/hy39/BindingAnal/tree/CityU/data/input/) folder in the BindingAnal repo.

<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/export.png" height="250">
</p>





***

# How to add new scenarios
To add a new scenario in the simulation,

### 1. Modify the script.
First we should come up with a (reasonable) name for the scenario. Afterwards, in [bindingavid_jobs_pc.R](https://github.com/jameshay218/antigenic_drift/blob/CityU/bindingavid/bindingavid_jobs_pc.R), we should edit the variables `param.filenames`, `param.inputFile`, and `param.types` and also add a new case in the flag.

For example, let's say that our new scenario is as follows:

>     param.types = single_adaptive_extreme 
>     param.filenames = input_params_SAE.csv
>     params.inputFile = hosts_1_ini.csv

<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/mod_script.png" height="200">
</p>

<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/mod_flagCase.png" height="250">
</p>



### 2. Add a new parameter file whenever necessary.
Go to the [inputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/inputs) subfolder to add the corresponding file whose name you stated in `param.filenames`. Note that the first field of the parameter file needs to **match** the corresponding variable stated in `param.types` (and by extension, `runName` too).

<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/mod_matchingVarNames.png" height="400">
</p>


### 3. Modify the 'outputs' subfolder.
Create a new subfolder under the [outputs](https://github.com/jameshay218/antigenic_drift/tree/CityU/bindingavid/outputs) subfolder and name it with the name we came up with in step 1.

<p align="center">
  <img src="https://github.com/jameshay218/antigenic_drift/wiki/images/mod_outFolder.png" height="150">
</p>

After following the above 3 steps, we're now set to simulate the new scenario!




***
