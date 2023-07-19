# Overview

This part of the tutorial is similar to the [creating a fluid density movie](https://github.com/leowerneck/ritetschool2023/wiki/Fluid-density-movie) one, except that now we are going to do a bit more post-processing to the data before generating the movie. In particular, `IllinoisGRMHD` does not compute the fluid radial velocity `v^{r}`, but only the Cartesian fluid three-velocity $v^{i} = (v^{x}, v^{y}, v^{z})$. Here we describe how to compute $v^{r}$ with the help of [`kuibit`](https://sbozzolo.github.io/kuibit/).

