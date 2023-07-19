# Overview

Using diagnostic thorns is crucial for our simulations, as the payloads of our simulations (e.g., gravitational waves) rely heavily on them. In this part of the tutorial we provide an overview of core diagnostic thorns in the Einstein Toolkit

# `SphericalSurfaces`

While `SphericalSurfaces` is not a thorn that performs any particular calculation, setting it up correctly is essential for many diagnostic thorns, such as the ones that compute the geometry of black hole apparent horizons and extract gravitational waves. Because of this, it is important that we understand how to set it up appropriately. Luckily, *a basic* set up of this thorn is quite simple. Take the example below, extracted from the [single puncture black hole](https://raw.githubusercontent.com/leowerneck/ritetschool2023/main/single_puncture_black_hole/single_puncture_black_hole.par) parameter file from this tutorial:

```
SphericalSurface::nsurfaces     = 2
SphericalSurface::maxntheta     = 81
SphericalSurface::maxnphi       = 120
SphericalSurface::ntheta        = [SphericalSurface::maxntheta, SphericalSurface::maxntheta]
SphericalSurface::nphi          = [SphericalSurface::maxnphi  , SphericalSurface::maxnphi  ]
SphericalSurface::radius        = [0, -CoordBase::xmin]
SphericalSurface::set_spherical = ["no", "yes"]
```