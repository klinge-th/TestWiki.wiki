The constraints of all defined volumes of interest (VOIs) are stored inside the [cst-cell](#cell). It is structured as follows:

<a name="cell" /a>
_Screenshot of the cst-cell:_  
[[/images/cstCellScreenshot.png]]

| Column | Content | Description |
| :----------: | :--- | :--- |
|   **1** 	| [**VOI index**](#VolInd) | number to identify the VOI |
|   **2**	| [**VOI name**](#VolName) | string describing the VOI |
|   **3**	| [**VOI type**](#VolType) | Specification whether the VOI is an organ at risk (OAR), a target volume or should be ignored  |
|   **4**	| [**Voxel indices**](#VoxInd) | Vector containing the indices of all voxels of the CT that are covered by the VOI	|
|   **5**	| [**Tissue parameters**](#TissParam) | Structure containing information about the tissue of the VOI and it's overlap priority |
|   **6**	| [**Dose parameters**](#DoseParam) | Structure containing information about the constraints used to calculate the objective function value |

<a name="VolInd" /a>
## VOI index

All defined VOIs are enumerated starting with 0. These indices are used to identify the organ during the treatment planning.

<a name="VolName" /a>
## VOI name

The VOI name is a string containing an organ name or a short description of the volume (e.g. 'BODY', 'Liver', 'GTV',...).

<a name="VolType" /a>
## VOI type

The VOI type specifies how the volume is considered during the treatment planning:

| VOI type | handling during treatment planning |
| :---------: | :--------------------------------: |
| _**TARGET**_ | The VOI will be **covered by dose spots** (defined in [stf](The-stf-struct)). During the fluence optimization it will be considered according to the defined [dose constraints](#DoseParam). |
| _**OAR**_ | The VOI will be **spared by dose spots** (defined in [stf](The-stf-struct)). During the fluence optimization it will be considered according to the defined [dose constraints](#DoseParam). |
| _**IGNORED**_ | The VOI will not be considered during the treatment planning. |

<a name="VoxInd" /a>
## Voxel indices

The indices of all voxels (of the [CT-cube](The-ct-struct)) that are covered by the VOI are stored in a vector (see [cst-cell](#cell)).  
As the same voxel can be covered by more than one VOI, the overlap priority (see [tissue parameters](#TissParam)) is defined to handle this discrepancy when calculating the objective function value.

<a name="TissParam" /a>
## Tissue parameters
[[/images/cstCellTissueParametersScreenshot.png]]

|  Field 	|  Description 	|
| :---:	| :---	|
| **Tissue class** 	| The [baseData-struct](The-baseData-struct) contains depth-dependent &#945;- and &#946;- values, which are different depending on the tissue class. This parameter defines the tissue class of the VOI. |
| **&#945;<sub>X<sub/>** | &#945; is the linear parameter of the linear-quadratic model, here the constant value for a photon irradiation is given. It is used to check the consistency of the [baseData-struct](The-baseData-struct) and the [cst](The-cst-cell) settings, and to calculate the reference effect in the [biological objective function](matRad_bioObjFunc.m). |
| **&#946;<sub>X<sub/>** | &#946; is the quadratic parameter of the linear-quadratic model, here the constant value for a photon irradiation is given. It is used to check the consistency of the [baseData-struct](The-baseData-struct) and the [cst](The-cst-cell) settings, and to calculate the reference effect in the [biological objective function](matRad_bioObjFunc.m). |
| **Priority** | The overlap priority defines to which VOI a voxel belongs, if there are several VOIs covering the same voxel. If the overlap priority is the same for two VOIs, "overlapping" voxels are considered twice (once for each VOI) during the calculation of the objective function value. |

<a name="DoseParam" /a>
## Dose parameters

Inside this struct there are 3 fields (see [screenshot-_square deviation_](#doseScreenshot) and [sceenshot-_EUD_](#EUDscreenshot)): the [parameter](#parameter), the [type](#type) and the [exponent](#exponent).  

<a name="doseScreenshot" /a>
[[/images/cstCellDoseParametersScreenshot.png]]
<a name="EUDscreenshot" /a>
[[/images/cstCellDoseParametersScreenshot2.png]]

<a name="parameter" /a>
The **parameter** field contains the information about the threshold dose and the penalty for each VOI:

|  Parameter 1 	| Parameter 2  	|
|---	|---	|
|   penalty value	| threshold value  	|

<a name="exponent" /a>
The **exponent** field contains the exponent _a_ for the EUD-method (see [type](#type)).  
For _a_ = ∞, the EUD is equal to the maximal dose, and for _a_ = −∞, the EUD is equal to the minimal dose. For _a_ = 1, the EUD is equal to the arithmetic mean, and for _a_ = 0, it is equal to the geometric mean.

<a name="type" /a>
The **type** field contains the information about how to treat deviations from the threshold dose:

|   Type	        |   Effect on the objective function	|
|---	                |---	|
| **square underdosing**  	| Only dose values lower than the threshold dose for this VOI are considered for the objective function. The deviations are squared, multiplied with the penalty value and added to the objective function value. To compensate for bigger contributions to the objective function by larger VOIs (volume &#8801; number of voxels), the penalty is divided by the number of voxels of the VOI.  	|
| **square overdosing**  	| Only dose values larger than the threshold dose for this VOI are considered for the objective function. The deviations are squared, multiplied with the penalty value and added to the objective function value. To compensate for bigger contributions to the objective function by larger VOIs (volume &#8801; number of voxels), the penalty is divided by the number of voxels of the VOI.  	|
| **square deviation**  	| Both dose values larger and smaller than the threshold dose for this VOI are considered for the objective function. All deviations are squared, multiplied with the penalty value and added to the objective function value. To compensate for bigger contributions to the objective function by larger VOIs (volume &#8801; number of voxels), the penalty is divided by the number of voxels of the VOI.   	|
| **mean**  	        | This method is only available, when using the physical optimization. All dose values inside this VOI are weighted with the specified, and normalized (see above), penalty (for this method no threshold dose is defined) and added to the objective function value.   	|
| **EUD**  	                | EUD is the abbreviation for equivalent uniform dose. For this method a penalty and an exponent _a_ have to be defined. For the calculation of the objective function value the dose in each voxel is taken to the power of _a_. Then the sum of all these values is taken (&#8721; D<sub>i</sub><sup>a</sup> ) and divided by the number of voxels. The _a_-th root of this value is then multiplied with the penalty and added to the objective function value. This method is only available for the physical optimization.	|