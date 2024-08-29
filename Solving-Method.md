# OpenFOAM Solver

For the test section where the study if focused on passive scalar transport, there is nothing necessitating a transient solve. Thus, for the initial solve, the SIMPLE solve method will create the CFD model. 

# SIMPLEFOAM File Structure

The files will be formed in the following folders:

## 0

These are the initial conditions for the flow parameters that the solver will be solved over the mesh. This will result in the following files that define the relation of the parameters to the boundary conditions:

*k-\omega model*
* epsilon
* f
* k
* nut
* nuTilda
* omega
* p
* U
* v2





# Works Cited

1. simpleFoam. OpenFOAM: User Guide v2112. 