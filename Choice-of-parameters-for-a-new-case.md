# Reminder
For compiling refer to notes on [_Compiling_](https://github.com/msandre/WindGen/wiki/Compiling).

# Explanation of input parameters

The demo setup file [`hdf5_demo_3d.wfs`](https://github.com/msandre/WindGen/blob/master/hdf5_demo/hdf5_demo_3d.wfs) contains the following parameters:
* the box size (positive real numbers without fractions or decimals)
   * _lx_: length of the box
   * _ly_: width of the box
   * _lz_: height of the box
* and respective refinement settings (positive integer numbers; a rectangular structured grid will be generated)
   * _rx_: grid refinement for _lx_, such that grid size _dx = lx/(2^rx)_
   * _ry_: grid refinement for _ly_, such that grid size _dx = ly/(2^ry)_
   * _rz_: grid refinement for _lz_, such that grid size _dx = lz/(2^rz)_
* _spectra_: a string input being one of
   * "kaimal"
   * "simiu"
   * "isotropic"
* parameters defining the wind flow (usage during the generation best seen in [`wfs.c`](https://github.com/msandre/WindGen/blob/master/src/wfs.c)) of which some
   * are used for generation of the fluctuating velocity components
      * _height_: positive real number to specify the reference height and influence the turbulence length (is proportional/will correlate with turbulence length, so for higher turbulence length specify higher reference height) 
      * _roughness_: positive real number to specify a roughness and influence the turbulence intensity (so the variance of the fluctuating components, could be chosen but not need to be the same as log roughness)
      * _conv_: positive integer number (has to be either 0 or 1) which serves as a switch to turn convolution on (based upon the convolution of spectral tensor component) or off (using a sheared spectrum approach based upon sheared tensor) during generation 
      * _umean_: a positive real number representing the mean reference velocity (at the reference height) used for initializing parameters for the fluctuating component as well as generating the mean wind profile
   * is additionally needed and stored (but not explicitly used in the generation) for creating a mean logarithmic profile to map the fluctuating components onto
      * _log roughness_: a positive real number representing the ground roughness (could be chosen but not need be the same as _roughness_) 

The wind generation process will result the fluctuating velocity components _vi'(t)_ (for _i= x, y, z_) in time for each point on the inlet.
* vx(t) = vx + vx'(t)
* vy(t) = vy + vy'(t)
* vz(t) = vz + vz'(t)

The mean velocity components _vi_ (for _i= x, y, z_) are defined by assuming a mean profile, see discussion below.
The coordinate _x_ for the generator has a pseudo-space meaning and should be related to the advancing over time _t_ in direction _x_ in the CFD domain.

To achieve the desired turbulence intensity and length, the wind generation has to be done iteratively such that a proper choice of _height_ and _roughness_ can be established. This will result in multiple HDF5 generated files. Bear in mind, that this generated wind from the generator will probably modify as the flow develops in the (empty) channel, most probably due to the mesh, time step and scheme used for the CFD simulation. So further iterations of generation and (empty) channel runs might be needed to establish the optimal parameters such that target wind conditions can be achieved where needed in the CFD domain. The _umean_, _log roughness_ and _height_ values will be used for the generation of the mean wind profile, here assuming a log-law. A [sample python process](https://github.com/msandre/WindGen/blob/master/solvers/kratos/kratos_inlet_process.py) for the usage with the CFD module of [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos) is available to show how this is created and mapped.

In the [`kratos_inlet_process.py`](https://github.com/msandre/WindGen/blob/master/solvers/kratos/kratos_inlet_process.py) the inside the `ImposeWindInletProcess` class the `CreateLogMeanProfile` function is responsible to initialize the mean velocity over the height as a log-law distribution. For users who want a pow-law distribution, this script need to be adapted by defining a `CreatePowMeanProfile` inside the class and a class `PowMeanProfile` similar to the class `LogMeanProfile`. The `bulk_wind_speed` is responsible for sweeping through the generated wind along axis _x_ and mapping data for each time step of the CFD simulation accordingly.

# Recommended choice of input parameters
The recommended choice of input parameters is presented using a generated and simulated case (SI units where applicable). 

Assuming the:
* Reference coordinate system:
   * _x_: length (streamwise)
   * _y_: width (spanwise)
   * _z_: height
* CFD domain size and respective settings (noted with capital letters)
   * lengths _Lx =1800.0, Ly = 860.0, Lz = 580.0_
   * (smallest) mesh sizing on the inlet _Dy, Dz ≈ 4.0_
   * total time _T = 600.0_
   * time step _DT = 0.02_
   * (resulting) total number of time steps _NT = T/DT = 30000_
   * the mean reference velocity _V = 40.0_

The recommended input parameters for the wind generator could be:
* the box sizes width and height compared to the inlet size of the CFD domain
   * _ly ≥ Ly_ taking _ly = 900.0_
   * _lz ≥ Lz_ taking _lz = 600.0_
   * _lx ≥ V * T_ taking _lx = 24000.0_ (note that _lx_ is not the same or is not related to _Lx_ as it has a different meaning)
* the grid sizing related to width and height such that
   * _ry_ such that _dy = ly/(2^ry) ≈ Dy_ taking _ry = 8_ resulting _dy = 3.5_
   * _rz_ such that _dz = lz/(2^rz) ≈ Dz_ taking _rz = 7_ resulting _dy = 4.7_
   * _rx_ such that
      * _2^rx ≤ NT_ so _rx ≤ 14.9_ because more pseudo-time steps in the generated wind will be filtered out by the time steps in the CFD
      * _dx ≈ (dy, dz) ≈ 4.0_ resulting _rx ≈ (12-13)_ leading to _dx ≈ (5.9-2.9)_ so that the elements in the rectangular grid of the generated wind have a very good (comparable) aspect ratio
      * _dx < (4dy, 4dz) ≈ 16.0_ resulting _rx ≈ (11-12)_ leading to _dx ≈ (11.7-5.9)_ so that the elements in the rectangular grid of the generated wind have an ok aspect ratio; the factor _n=4_ as a pre-multiplier is up to the user depending on how strict this criteria is aimed to be
      * _dx ≤(1/1 or 1/2) * V/f_, where V = 40.0 is the mean reference velocity (defined above) and _f = 2.0_ is a characteristic cutoff frequency (above which probably frequency content is not so relevant), where _V/f = 20.0_ will have the meaning of a minimum relevant characteristic length scale to be captured, here resulting _dx = (10.0-20.0)_ leading to _rx ≈ (11-10)_ ; the multiplying factor _1/n_ (here using either _1/1_ or _1/2_) is a choice up to the user depending on how strict this criteria is aimed to be
      * for this case taking _rx = (11-12)_ leading to _dx = (11.7-5.9)_

# Further notes on input parameters and the generated file

For this case a sample input `*.wfs` file is would be the following following:
```Shell
{ 
Box { lx = 24000 ly = 900 lz = 600 rx = 11 ry = 8 rz = 7 }
umean = 29.5 height = 50.0 roughness = 0.75 conv = 1
log roughness = 0.75
spectra = kaimal 
}
```

The generated `*.H5` file will store _(2^11 * 2^8 * 2^7)*3 + 6 ≈ 2^26 * 3_ doubles (and a string), resulting in a file size of 1.6 GB, the keys in the generated file being:

`['log_z0', 'lx', 'ly', 'lz', 'spectra', 'u', 'umean', 'v', 'w', 'z', 'z0']`

The keys and values will be used in an inlet process (such as the one for Kratos presented above) with the attributes `['lx', 'ly', 'lz', 'log_z0', 'z', 'umean']` being set in the constructor of the class `ImposeWindInletProcess` and the fluctuating values `['u', 'v', 'w']` being initialized in the function `Create3DMappers` thereafter being interpolated and superposed onto the mean profile in the function `AssignVelocity`.


A version with more resolution along _x_ and better size ratio:
```Shell
{ 
Box { lx = 24000 ly = 900 lz = 900 rx = 12 ry = 8 rz = 8 }
umean = 29.5 height = 50.0 roughness = 0.75 conv = 1
log roughness = 0.75
spectra = kaimal 
}
```

The generated `*.H5` file will store _(2^12 * 2^8 * 2^8) * 3 + 6 ≈ 2^28 * 3_ doubles, so 4 times more than the one generated with previous settings. Also expect a file approximately 4 times larger.