# Explanation of input parameters

The [demo setup file](https://github.com/msandre/WindGen/blob/master/hdf5_demo/hdf5_demo_3d.wfs) contains the following parameters:
* the box size (positive real numbers without fractions or decimals)
   * _lx_: length of the box
   * _ly_: width of the box
   * _lz_: height of the box
* and respective refinement settings (positive integer numbers; a rectangular structured grid will be generated)
   * _rx_: grid refinement for _lx_, such that grid size _hx = lx/2^rx_
   * _ry_: grid refinement for _ly_, such that grid size _hx = ly/2^ry_
   * _rz_: grid refinement for _lz_, such that grid size _hx = lz/2^rz_
* _spectra_: a string input being one of
   * "kaimal"
   * "simiu"
   * "isotropic"
* parameters defining the wind flow of which
   * are used for generation of the fluctuating velocity components
      * _height_: positive real number to specify the reference height and influence the turbulence length (is proportional/will correlate with turbulence length, so for higher turbulence length specify higher reference height) 
      * _roughness_: positive real number to specify a roughness and influence the turbulence intensity (so the variance of the fluctuating components, could be chosen but not need to be the same as log roughness)
      * _conv_: positive integer number (has to be either 0 or 1) which serves as a switch to turn convolution on or off during generation 
   * are additionally needed and stored (but not explicitly used in the generation) for creating a mean logarithmic profile to map the fluctuating components onto
      * _umean_: a positive real number representing the mean reference velocity (at the reference height) used for generating the mean wind profile  
      * _log roughness_: a positive real number representing the ground roughness (could be chosen but not need be the same as _roughness_) 

The wind generation process will result the fluctuating velocity components _vi'(t)_ (for _i= x, y, z_) in time for each point on the inlet.
* vx(t) = vx + vx'(t)
* vy(t) = vy + vy'(t)
* vz(t) = vz + vz'(t)

The mean velocity components _vi_ (for _i= x, y, z_) are defined by assuming a mean profile, see discussion below.
The coordinate _x_ for the generator has a pseudo-space meaning and should be related to the advancing over time _t_ in direction _x_ in the CFD domain.

To achieve the desired turbulence intensity and length, the wind generation has to be done iteratively such that a proper choice of _height_ and _roughness_ can be established. This will result in multiple HDF5 generated files. Bear in mind, that this generated wind from the generator will probably modify as the flow develops in the (empty) channel, most probably due to the mesh, time step and scheme used for the CFD simulation. So further iterations of generation and (empty) channel runs might be needed to establish the optimal parameters such that target wind conditions can be achieved where needed in the CFD domain. The _umean_, _log roughness_ and _height_ values will be used for the generation of the mean wind profile, here assuming a log-law. A [sample python process](https://github.com/msandre/WindGen/blob/master/solvers/kratos/kratos_inlet_process.py) for the usage with the CFD module of [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos) is available to show how this is created and mapped.

In the `kratos_inlet_process.py` the inside the `ImposeWindInletProcess` class the `CreateLogMeanProfile` function is responsible to initialize the mean velocity over the height as a log-law distribution. For users who want a pow-law distribution, this script need to be adapted by defining a `CreatePowMeanProfile` inside the class and a class `PowMeanProfile` similar to the class `LogMeanProfile`. 

# Choice of input parameters
The recommended choice of input parameters is presented using a generated and simulated case. 

For this case a sample input `*.wfs` file is would be the following following:
```Shell
{ 
Box { lx = 24000 ly = 900 lz = 600 rx = 11 ry = 8 rz = 7 }
umean = 29.5 height = 50.0 roughness = 0.75 conv = 1
log roughness = 0.75
spectra = kaimal 
}
```

Or a version with more resolution along x and better size ratio:
```Shell
{ 
Box { lx = 24000 ly = 900 lz = 900 rx = 12 ry = 8 rz = 8 }
umean = 29.5 height = 50.0 roughness = 0.75 conv = 1
log roughness = 0.75
spectra = kaimal 
}
```