_Screenshot of the stf structure:_  
[[/images/stfStructScreenshot.png]]

| gantry angle 	| couch angle  	| bixel width  	| radiation mode| number of Rays| ray	| source point 	| number of bixels per ray 	| total number of bixels|
|:-:	|:-:	|:-:	|:-:	|:-:	|:-:	|:-:	|:-:	|:-:	|
| specification of the gantry angle for each beam in °. Range: 0° - 359°	| specification of the couch angle for each beam in °. Range 0°-359°  	| **Photons:** lateral width of each bixel. **Particles:** lateral spot spacing.  	| Specification of the radiation mode. Options are: 'photons', 'protons' or 'carbon'  	| Number of rays for each beam  	| the [ray substructure](#ray) contains the information about the position and orientation of each ray / bixel for a single beam	| Position of the beam source in LPS coordinates| **Photons:** each ray is a single bixel. **Paricles:** [number of bixels / dose spots along each ray](numOfBixels)   	| total number of bixels for each beam  	|



| Field				| Description   	|
|---				|---		|
| gantry angle			| specification of the gantry angle for each beam in °. Range: 0° - 359° |
| couch angle  			| specification of the couch angle for each beam in °. Range: 0°-359° |
| bixel width  			| **Photons:** lateral width of each bixel. **Particles:** lateral spot spacing. |
| radiation mode		| Specification of the radiation mode. Options are: 'photons', 'protons' or 'carbon' |
| number of Rays		| Number of rays for each beam |
| ray				| the [ray substructure](#ray) contains the information about the position and orientation of each ray / bixel for a single beam   		|
| source point			| Position of the beam source in LPS coordinates	|
| number of bixels per ray	| **Photons:** each ray is a single bixel. **Paricles:** [number of bixels / dose spots along each ray](numOfBixels) |
| total number of bixels	| total number of bixels for each beam	|


<a name="ray" \a>
## stf.ray substructure
_Screenshot of the stf.ray substructure:_  
[[/images/stfStructRayScreenshot.png]]

<a name="energy" \a>
### stf.ray.energy substructure
_Screenshot of the stf.ray.energy substructure:_  
[[/images/stfStructRayEnergyScreenshot.png]]

<a name="numOfBixels" \a>
## stf.numOfBixels substructure
_Screenshot of the stf.numOfBixels substructure:_  
[[/images/stfStructNumOfBixelsScreenshot.png]]