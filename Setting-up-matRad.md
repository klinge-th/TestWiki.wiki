[**HOME**](Home) > [**MATRAD SETUP GUIDE**](Setting up matRad)

1. [Get a local copy of matRad](#step1)
2. [Open matRad folder in MATLAB](#step2)
3. [Set patient-specific parameters](#step3)
4. [Execute inverse planning](#step4)
5. [Import additional patient data](#step5)

<a name="step1" />
## Step 1: Get a local copy of matRad

To get a local copy of [matRad](https://github.com/e0404/matRad) you have two options:

1. [Download the .zip folder](#getCopy1)
2. [Clone the Repository](#getCopy2)

<a name="getCopy1" />
**Dowloading the matRad.zip folder**

To get a copy of matRad you can either download the *.zip folder from the [matRad repository on Github](https://github.com/e0404/matRad) or use [this link](https://github.com/e0404/matRad/archive/master.zip).

Once you downloaded the matRad.zip folder you can unzip the files to your desired location.

<a name="getCopy2" />
**Cloning the matRad Repository**

If you wish to use the matRad repository you need to clone it. It is recommended to first fork the repository, otherwise you will not be able to push changes to the online repository (unless you are a collaborator).

To clone the repository you can either use the url (see [Cloning a repository](https://help.github.com/articles/cloning-a-repository/)) to download the files via the command line or click the "Clone in Desktop" button. Both options are provided on the [matRad github page](https://github.com/e0404/matRad).

<a name="step2" />
## Step 2: Open matRad folder in MATLAB

To use matRad you need to open the matRad folder in MATLAB.
Open MATLAB and navigate to the location of the files, if you have cloned the repository it is most likely located in your local Github folder (e.g."C:\Users\username\Documents\GitHub\matRad").

Inside the matRad folder there are several MATLAB-functions used to run matRad, named "matRad_*.m, and *.mat files containing base data and exemplary patient data sets.
The main script to run matRad is called "matRad.m". It can be executed section by section.

<a name="step3" />
## Step 3: Set patient-specific parameters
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

<a name="step4" />
## Step 4: Execute inverse planning
The matRad.m script can now be executed step by step:

1. [generate steering file](#STF)
2. [dose calculation](#doseCalc)
3. [dose visualization](#doseVis)
4. [inverse planning for IMRT](#invPlanning)
5. [sequencing](#sequencing)
6. [calculate DVH and conformity index](#DVH)

<a name="STF" />
**1. generate steering file**

In this section the steering file (stf) is created and the matRad steering information is stored as a struct.

[[/images/STFScreenshot.png]]

<a name="doseCalc" />
**2. dose calculation**

In this section the Dij-matrix for the defined beam angles is calculated.

[[/images/doseCalcScreenshot.png]]

<a name="doseVis" />
**3.dose visualization**

In this section the dose is calculated using default bixel weights of 1. The resulting dose distribution is then visualized.

[[/images/doseVisScreenshot.png]]

<a name="invPlanning" />
**4. inverse planning for IMRT**

In this section the inverse planning is executed to find the bixel weights minimizing the objective function.

[[/images/invPlanningScreenshot.png]]

<a name="sequencing" />
**5. sequencing**

For photon IMRT the application of a multileaf collimator is necessary. By sequencing the applicable dose distribution can be simulated. The fourth input of matRad_xiaLeafSequencing(wOpt,stf,pln,**7**,0) is the number of stratification levels. You can adjust this number to use the number of levels you want.

[[/images/sequencingScreenshot.png]]

<a name="DVH" />
**6. calculate DVH and conformity index**

In this section the Dose-Volume-Histogram and the conformity index are calculated and visualized.

[[/images/DVHScreenshot.png]]

<a name="step5" />
## Step 5: Import additional patient data

This functionality is not yet fully supported