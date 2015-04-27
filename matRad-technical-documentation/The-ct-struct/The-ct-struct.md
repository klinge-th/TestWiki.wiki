The ct structure contains the 3D-CT-cube ([cube](#ct-cube)), obtained from the planning-CT, and the voxel resolution ([resolution](#resolution)).

_Screenshot of the ct-struct:_  
[[/images/ctDataScreenshot.png]]

<a name="ct-cube"/>
## ct.cube
The cube is a N<sub>x</sub> &times; N<sub>y</sub> &times; N<sub>z</sub> -matrix (_N<sub>x,y,z</sub> = number of voxels in x-,y-,z-direction_) containing the water equivalent thickness of each voxel.


<a name="resolution"/>
## ct.resolution
The resolution specifies the size of each voxel in x-, y-, and z-direction.