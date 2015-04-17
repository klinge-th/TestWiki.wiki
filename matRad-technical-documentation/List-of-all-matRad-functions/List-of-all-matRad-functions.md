On this page you can find an alphabetical list of all MATLAB functions, including a short description of their purpose, that are used for the execution of matRad.

#alphabetical list of all functions used in matRad

  MATLAB function							| Short description
 :----------------------------------------------------------------------|----------------------------------------
 [**matRad.m**](matRad.m)						| This is the main script that is used to run matRad and call all required functions.
 [**matRad_bioObjFunc.m**](matRad_bioObjFunc.m)				| Function returns the objective function value and it's gradient, with respect to the biological effect, for a given set of beam weights.
 [**matRad_calcDVH.m**](matRad_calcDVH.m)				| Function to calculate the points of a DVH (dose-volume-histogram) for all given VOIs (volumes of interest). The results are displayed together with several dose parameters.
 [**matRad_calcLQParameter.m**](matRad_calcLQParameter.m)		| Function to calculate the &#945;- and &#946;-values at a certain depth in dependence on the tissue type and radiation mode.
 [**matRad_calcParticleDose.m**](matRad_calcParticleDose.m)		| Function creates the Dij-struct (containing the dose-influence-matrix) for the given patient and beam configuration when using protons or carbon ions.
 [**matRad_calcParticleDoseBixel.m**](matRad_calcParticleDoseBixel.m)	| Function calculates the dose deposition of a single bixel of a certain beam.
 [**matRad_calcPhotonDose.m**](matRad_calcPhotonDose.m)			| Function creates the Dij-struct (containing the dose-influence-matrix) for the given patient and beam configuration when using photons
 [**matRad_calcPhotonDoseBixel.m**](matRad_calcPhotonDoseBixel.m)	| Function calculates the dose deposition of a single ray of a certain beam. 
 [**matRad_calcRadGeoDists.m**](matRad_calcRadGeoDists.m)		| Function calculates the radiological depths and lateral distances.
 [**matRad_generateStf.m**](matRad_generateStf.m)			| Function uses the ct, cst, pln and machine-data to create the "steering file" (stf). The stf contains the information about the rays/dose spots covering the target volume.
 [**matRad_getIsoCenter.m**](matRad_getIsoCenter.m)			| Function reads out the coordinates of all target voxels and calculates the mean of the target voxel positions (= isocenter).
 [**matRad_inversePlanning.m**](matRad_inversePlanning.m)		| Function defines the objective function according to the chosen treatment options and starts the optimization (see matRad_optimize.m). Afterwards the results are stored in the optResult struct.
 [**matRad_modCst.m**](matRad_modCst.m)					| Short-description not yet available...[[/images/underConstruction.png | width = 64px]]
 [**matRad_mxCalcDose.m**](matRad_mxCalcDose.m)				| Function calculates the actual dose distribution resulting from a given set of beam weights.
 [**matRad_objFunc.m**](matRad_objFunc.m)				| Function returns the objective function value and it's gradient for a given set of beam weights.
 [**matRad_optimize.m**](matRad_optimize.m)				| Function uses the LBSGF algorithm to minimize the objective function with respect to the bixel weights and returns the optimized weights.
 [**matRad_progress.m**](matRad_progress.m)				| Function to print the progress of a loop into the command window.
 [**matRad_siddonRayTracer.m**](matRad_siddonRayTracer.m)		| Funciton calculates the radiological depths along a central ray.
 [**matRad_visCtDose.m**](matRad_visCtDose.m)				| Function displays the patient ct and visualizes the dose distribution. Several options allow the visualization of different parameters.
 [**matRad_xiaLeafSequencing.m**](matRad_xiaLeafSequencing.m)		| Function simulates the sequencing of the MLC (multileaf collimator) with a given set of dose levels.