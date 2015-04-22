_(There has been an update to matRad, the changes are not yet worked into this guide)_  
To execute the matRad script using MATLAB you need to:

1. [Open matRad folder in MATLAB](#step1)
2. [Set patient-specific parameters](#step2)
3. [Execute inverse planning](#step3)
4. [Import additional patient data](#step4)

<a name="step1" />
## Step 1: Open matRad folder in MATLAB

To use matRad you need to open the matRad folder in MATLAB.
Open MATLAB and navigate to the location of the files, if you have cloned the repository it is most likely located in your local Github folder (e.g."C:\Users\username\Documents\GitHub\matRad").

Inside the matRad folder there are several MATLAB-functions used to run matRad, named "matRad_*.m, and *.mat files containing base data and exemplary patient data sets.
The main script to run matRad is called "matRad.m". It can be executed section by section.

<a name="step2" />
## Step 2: Set patient-specific parameters
In the first section the patient specific parameters have to be set ([see image below](#parametersScreenshot)).:

1. [Which patient (-data) should be loaded](#patientSelection)
2. [Which beam angles should be used](#angles)
3. [Which radiation mode should be used](#radMode)

<a name="patientSelection" />
**Selecting a patient**
The lines 35-38 in the [screenshot](#parametersScreenshot) show the patient data sets available by default. Un-comment the data set you wish to use. The dose parameters for the different Volumes (min. dose, max. dose, penalties) are set within the patient data set (cst). If you wish you can adjust these parameters before executing matRad.

<a name="angles" />
**Selecting beam angles**
The lines 45-46 in the [screenshot](#parametersScreenshot) are used to set the gantry and couch angles. Here you can set any angles from 0-359°. Make sure, that you always create pairs of gantry and couch angles, otherwise you won't be able to execute the inverse planning!

<a name="radMode" />
**Selecting radiation mode**
The Radiation mode can be set in line 50 in the [screenshot](#parametersScreenshot). You can choose between photons, protons and carbon. If you decide to use protons or carbon, it is possible to set the lateral spot spacing.

The other parameters set in this section are generated automatically and should not be changed.

<a name="parametersScreenshot" />
Screenshot of the parameters section:
[[/images/parametersScreenshot.png]]

<a name="step3" />
## Step 3: Execute inverse planning
The matRad.m script can now be executed step by step:

1. [load settings](#Settings)
2. [generate steering file](#STF)
3. [dose calculation](#doseCalc)
4. [dose visualization](#doseVis)
5. [inverse planning for IMRT](#invPlanning)
6. [sequencing](#sequencing)
7. [calculate DVH and conformity index](#DVH)

To evaluate a single section you have to "activate" it (left mouse-click inside section) and then use "ctrl + enter" or use right mouse-click -> Evaluate Current Section.

<a name="Settings" />
**1. load settings**

Now you can execute the first section. You should get a visualization of the planning-CT.

[[/images/visPatScreenshot.png | width = 650px]]

<a name="STF" />
**2. generate steering file**

In this section the steering file (stf) is created and the matRad steering information is stored as a struct.

[[/images/STFScreenshot.png]]

The Command Window should show you the progress

[[/images/calcSTFScreenshot.png]]

<a name="doseCalc" />
**3. dose calculation**

In this section the Dij-matrix for the defined beam angles is calculated.

[[/images/doseCalcScreenshot.png]]

Again the progress should be shown in the Command Window.

[[/images/doseCalcProgScreenshot.png]]

<a name="doseVis" />
**4. dose visualization**

In this section the dose is calculated using default bixel weights of 1. The resulting dose distribution is then visualized.

[[/images/doseVisScreenshot.png]]
[[/images/doseVisScreenshot2.png | width = 650px]]

<a name="invPlanning" />
**5. inverse planning for IMRT**

In this section the inverse planning is executed to find the bixel weights minimizing the objective function.

[[/images/invPlanningScreenshot.png]]

During this process, the current objective function value is displayed:

[[/images/invPlanningProgScreenshot.png]]

Once the objective function is minimized, the dose distribution, using the optimized beam weights, is calculated and visualized:

[[/images/invPlanningVisScreenshot.png | width = 650px]]

<a name="sequencing" />
**6. sequencing**

For photon IMRT the application of a multileaf collimator is necessary. By sequencing the applicable dose distribution can be simulated. The fourth input of _matRad_xiaLeafSequencing(wOpt,stf,pln,**7**,0)_ is the number of stratification levels. You can adjust this number to use the number of levels you want.

[[/images/sequencingScreenshot.png]]

Once the sequencing is finished, the new dose distribution is calculated and visualized:

[[/images/sequencingVisScreenshot.png | width = 650px]]

<a name="DVH" />
**7. calculate DVH and conformity index**

In this section the Dose-Volume-Histogram and the conformity index are calculated and visualized.

[[/images/DVHScreenshot.png]]

[[/images/DVHVisScreenshot.png | width = 650px]]

<a name="step4" />
## Step 4: Import additional patient data

This functionality is not yet fully supported