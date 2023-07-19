# Overview

Using diagnostic thorns is crucial for our simulations, as the payloads of our simulations (e.g., gravitational waves) rely heavily on them. In this part of the tutorial we provide an overview of core diagnostic thorns in the Einstein Toolkit

# `SphericalSurfaces`

While `SphericalSurfaces` is not a thorn that performs any particular calculation, setting it up correctly is essential for many diagnostic thorns, such as the ones that compute the geometry of black hole apparent horizons and extract gravitational waves. Because of this, it is important that we understand how to set it up appropriately. Luckily, *a basic* set up of this thorn is quite simple. Take the example below, which is a slight modification from the configuration in the [single puncture black hole](https://raw.githubusercontent.com/leowerneck/ritetschool2023/main/single_puncture_black_hole/single_puncture_black_hole.par) parameter file:

```
SphericalSurface::nsurfaces        = 1
SphericalSurface::maxntheta        = 81
SphericalSurface::maxnphi          = 120
SphericalSurface::ntheta[0]        = SphericalSurface::maxntheta
SphericalSurface::nphi[0]          = SphericalSurface::maxnphi
SphericalSurface::radius[0]        = 1024
SphericalSurface::set_spherical[0] = "yes"
```

Note that the parameters `SphericalSurface::ntheta`, `SphericalSurface::nphi`, `SphericalSurface::radius`, and `SphericalSurface::set_spherical` are all arrays, and thus an equivalent configuration reads

```
SphericalSurface::nsurfaces     = 1
SphericalSurface::maxntheta     = 81
SphericalSurface::maxnphi       = 120
SphericalSurface::ntheta        = [SphericalSurface::maxntheta]
SphericalSurface::nphi          = [SphericalSurface::maxnphi]
SphericalSurface::radius        = [1024]
SphericalSurface::set_spherical = ["yes"]
```

In this example we define a single spherical surface of radius $r=1024$ and with $N_{\theta}=81$ and $N_{\varphi}=120$ points in the $\theta$ and $\varphi$ directions, respectively. Further, we tell the thorn: "set this spherical surface", which means no other thorn is going to set its location and/or size for us. Once this surface is set, we can reference it via the index "0".

An example that sets up two spherical surfaces is the following:

SphericalSurface::nsurfaces     = 2
SphericalSurface::maxntheta     = 81
SphericalSurface::maxnphi       = 120
SphericalSurface::ntheta        = [SphericalSurface::maxntheta, SphericalSurface::maxntheta]
SphericalSurface::nphi          = [SphericalSurface::maxnphi  , SphericalSurface::maxnphi  ]
SphericalSurface::radius        = [0, 1024]
SphericalSurface::set_spherical = ["no", "yes"]

Note that while the two surfaces have the same number of points in the $\theta$ and $\varphi$ directions, they are set up quite differently. The second surface, which would now be referenced via the index "1", is the same surface from the previous example. However the first surface, referenced via the index "0", has a radius of zero. At the same time, we have told the thorn: "do not set this spherical surface". This means there is an expectation that another thorn (such as `AHFinderDirect`) will reference this surface and add more information to it, as we will see.

# `AHFinderDirect`

`AHFinderDirect` is a thorn that computes apparent horizons. We will not discuss the details of what the thorn is doing to obtain the apparent horizons, but simply focus on how to configure it correctly in a parameter file. For more details, please refer to the [official documentation](http://einsteintoolkit.org/thornguide/EinsteinAnalysis/AHFinderDirect/documentation.html).

Let us assume we are dealing with a single black hole. In that case, there is only one horizon on the grid that we are interested in finding. If we further assume that this black hole is located at the origin, then many of the default values for parameters in `AHFinderDirect` are already set correctly, and configuring the thorn can be as simple as:

```
AHFinderDirect::N_horizons                             = 1
AHFinderDirect::initial_guess__coord_sphere__radius[1] = 0.3
AHFinderDirect::which_surface_to_store_info        [1] = 0
```

Note that, much like `SphericalSurfaces` is capable of handling multiple spherical surfaces, `AHFinderDirect` is capable of handling multiple apparent horizons. However, the horizon with the index "0" appears to be special, as I can never get it to work correctly. This is why in the configuration above we are setting the horizon indexed by "1", even though there is only one horizon on the grid.

To find a horizon, we must provide a guess for where the horizon is located, as well as an estimate for its size. In the example above, the horizon is expected to be at the origin and we thus do not provide any guess for the horizon's position because the default values are all zero. We do, however, provide an estimate for the radius of the horizon. Finally, we also tell `AHFinderDirect` where to store the information of the horizon, if it is able to find it. In the example above, it is implicitly said 'store the horizon information on the `SphericalSurface` of index "0"'.

Suppose, now, our horizon was located at $(x,y,z)=(5,-2,0.5)$. If the horizon was not centered at the origin, then one could configure `AHFinderDirect` as follows.

```
AHFinderDirect::N_horizons                               = 1
AHFinderDirect::move_origins                             = yes
AHFinderDirect::initial_guess__coord_sphere__radius  [1] = 0.3
AHFinderDirect::origin_x                             [1] = 5
AHFinderDirect::origin_y                             [1] = -2
AHFinderDirect::origin_z                             [1] = 0.5
AHFinderDirect::initial_guess__coord_sphere__x_center[1] = AHFinderDirect::origin_x[1]
AHFinderDirect::initial_guess__coord_sphere__y_center[1] = AHFinderDirect::origin_y[1]
AHFinderDirect::initial_guess__coord_sphere__z_center[1] = AHFinderDirect::origin_z[1]
AHFinderDirect::which_surface_to_store_info          [1] = 0
```

Disclaimer: I am not certain what the parameter `AHFinderDirect::move_origins` does, but I found greater success after adding it!

Now let us assume we have two black holes on the grid, one located at $(x,y,z)=(-5,0,0)$ and one at $(x,y,z)=(+5,0,0)$. One possible configuration for `SphericalSurfaces` and `AHFinderDirect` that is able to handle both horizons is

```
#-----------------------------------------------------------
# Parameters for thorn: CactusNumerical/SphericalSurface
#-----------------------------------------------------------
SphericalSurface::nsurfaces = 2
SphericalSurface::maxntheta = 81
SphericalSurface::maxnphi   = 120
SphericalSurface::ntheta    = [SphericalSurface::maxntheta, SphericalSurface::maxntheta]
SphericalSurface::nphi      = [SphericalSurface::maxnphi  , SphericalSurface::maxnphi  ]

#-----------------------------------------------------------
# Parameters for thorn: EinsteinAnalysis/AHFinderDirect
#-----------------------------------------------------------
AHFinderDirect::N_horizons                               = 2
AHFinderDirect::move_origins                             = yes
AHFinderDirect::initial_guess__coord_sphere__radius  [1] = 0.3
AHFinderDirect::origin_x                             [1] = 5
AHFinderDirect::initial_guess__coord_sphere__x_center[1] = AHFinderDirect::origin_x[1]
AHFinderDirect::which_surface_to_store_info          [1] = 0

AHFinderDirect::initial_guess__coord_sphere__radius  [2] = 0.3
AHFinderDirect::origin_x                             [2] = -5
AHFinderDirect::initial_guess__coord_sphere__x_center[2] = AHFinderDirect::origin_x[2]
AHFinderDirect::which_surface_to_store_info          [2] = 1
```

# `QuasiLocalMeasures`

Let us continue with our previous example of having two spherical surfaces and two apparent horizons on the grid. We can now use the thorn `QuasiLocalMeasures` to compute useful quantities associated with the apparent horizon, such as its linear and angular momentum. We will again not worry about how this is done and focus exclusively on the most basic configuration for this thorn, asking the reader to refer to the [official thorn documentation](https://einsteintoolkit.org/thornguide/EinsteinAnalysis/QuasiLocalMeasures/documentation.html) for more information.

```
QuasiLocalMeasures::verbose       = "yes"
QuasiLocalMeasures::num_surfaces  = 2
QuasiLocalMeasures::surface_index = [0, 1]
```

Note that `QuasiLoccalMeasures` is capable of computing quantities other than those associated with apparent horizons. It can also compute, for example, integrals on spherical surfaces, which can give us the ADM mass and momentum, for example. To do that, we can set up additional spherical surfaces and ask `QuasiLocalMeasures` to work on them as well. The example below does this by adding two extra surfaces at $r=512$ and $r=1024$.

```
#-----------------------------------------------------------
# Parameters for thorn: CactusNumerical/SphericalSurface
#-----------------------------------------------------------
SphericalSurface::nsurfaces = 4
SphericalSurface::maxntheta = 81
SphericalSurface::maxnphi   = 120
SphericalSurface::ntheta    = [SphericalSurface::maxntheta, SphericalSurface::maxntheta, SphericalSurface::maxntheta, SphericalSurface::maxntheta]
SphericalSurface::nphi      = [SphericalSurface::maxnphi  , SphericalSurface::maxnphi  , SphericalSurface::maxnphi  , SphericalSurface::maxnphi]
SphericalSurface::radius        = [0, 0, 512, 1024]
SphericalSurface::set_spherical = ["no", "no", "yes", "yes"]

#-----------------------------------------------------------
# Parameters for thorn: EinsteinAnalysis/AHFinderDirect
#-----------------------------------------------------------
AHFinderDirect::N_horizons                               = 2
AHFinderDirect::move_origins                             = yes
AHFinderDirect::initial_guess__coord_sphere__radius  [1] = 0.3
AHFinderDirect::origin_x                             [1] = 5
AHFinderDirect::initial_guess__coord_sphere__x_center[1] = AHFinderDirect::origin_x[1]
AHFinderDirect::which_surface_to_store_info          [1] = 0

AHFinderDirect::initial_guess__coord_sphere__radius  [2] = 0.3
AHFinderDirect::origin_x                             [2] = -5
AHFinderDirect::initial_guess__coord_sphere__x_center[2] = AHFinderDirect::origin_x[2]
AHFinderDirect::which_surface_to_store_info          [2] = 1

#-----------------------------------------------------------
# Parameters for thorn: EinsteinAnalysis/QuasiLocalMeasures
#-----------------------------------------------------------
QuasiLocalMeasures::verbose       = "yes"
QuasiLocalMeasures::num_surfaces  = 4
QuasiLocalMeasures::surface_index = [0, 1, 2, 3]
```