The EAFE discretization is made to assembl the stiffness matrix for a generic
convection diffusion reaction equation:

-div(diff * grad(u) + conv * u) + reac * u.

To use it, you can call
```Python 
eafe_assemble(mesh, diff, conv, reac, boundary)
```
where
* mesh: mesh defining finite element space
* diff: DOLFIN expression for diffusion
* conv: DOLFIN expression for convection
* reac: [optional] DOLFIN expression for reaction
* boundary: [optional] function taking in spatial coordinate and on_boundary boolean to determine whether coordinate is on a Dirichlet boundary (boundary condition is assumed to be zero)