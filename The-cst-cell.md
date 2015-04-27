The constraints of all defined volumes are stored inside the [cst-cell](#cell). It is structured as follows:

<a name="cell" /a>
_Screenshot of the cst-cell:_  
[[/images/cstCellScreenshot.png]]

| Column number | Content | Description |
| :----------- | :--- | :--- |
|   **1** 	| [**Volume index**](#VolInd) | number to identify the volume |
|   **2**	| [**Volume name**](#VolName) | string describing the volume |
|   **3**	| [**Volume type**](#VolType) | Specification whether the volume is an organ at risk (OAR), a target volume or should be ignored  |
|   **4**	| [**Voxel indices**](#VoxInd) | Vector containing the indices of all voxels of the CT that are covered by the volume	|
|   **5**	| [**Tissue parameters**](#TissParam) | Structure containing information about the tissue of the volume and it's overlap priority |
|   **6**	| [**Dose parameters**](#DoseParam) | Structure containing information about the constraints used to calculate the objective function value |

<a name="VolInd" /a>
## Volume index

All defined volumes are enumerated starting with 0. These indices are used to identify the organ during the treatment planning.

<a name="VolName" /a>
## Volume name

The Volume name is a string containing an organ name or a short description of the volume (e.g. 'BODY', 'Liver', 'GTV',...).

<a name="VolType" /a>
## Volume type

The volume type specifies how the volume is considered during the treatment planning:

| Volume type | handling during treatment planning |
| :---------: | :--------------------------------: |
| TARGET      | The volume will be **covered by dose spots** (defined in [stf](The-stf-struct)). During the fluence optimization it will be considered according to the defined [dose constraints](#DoseParam). |
| OAR         | The volume will be **spared by dose spots** (defined in [stf](The-stf-struct)). During the fluence optimization it will be considered according to the defined [dose constraints](#DoseParam). |
| IGNORED     | The volume will not be considered during the treatment planning. |

<a name="VoxInd" /a>
## Voxel indices

The indices of all voxels (of the [CT-cube](The-ct-struct)) that are covered by the volume are stored in a vector (see [cst-cell](#cell)).  
As the same voxel can be covered by more than one volume, the overlap priority (see [tissue parameters](#TissParam)) is defined to handle this discrepancy when calculating the objective function value.

<a name="TissParam" /a>
## Tissue parameters
[[/images/cstCellTissueParametersScreenshot.png]]

<a name="DoseParam" /a>
## Dose parameters
[[/images/cstCellDoseParametersScreenshot.png]]