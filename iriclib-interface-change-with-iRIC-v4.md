# iriclib interface change with iRIC v4

With iRIC v4, new version of iriclib is released, for improvements and cleaning the APIs.

## Changing internal structure

iriclib used to use cgnslib, but now it does not use cgnslib, but uses HDF5 library directly.

Because of this change, iriclib can open CGNS file much faster, and more stable.

## Add function to output multiple grids

New iRIClib has function to output calculation results for multiple grids.

Functions for outputting multiple grids has **"_withgridid"** suffix.

Ex. Outputting calculation results for both 2D and 3D grid
```
gridid_2d = 1  ! gridid for 2D grid is 1.

! output 3D grid. gridid_3d is the grid ID for 3D grid.
call cg_iric_write_grid3d_coords_withgridid(fid, isize, jsize, ksize, x, y, z, gridid_3d, ier)

do while (t < tmax)
  (calculation)

  call cg_iric_write_sol_node_real_withgridid(fid, gridid_2d, 'Depth', depth, ier) ! output 2D result
  call cg_iric_write_sol_node_real_withgridid(fid, gridid_3d, 'Concentration', concentration, ier) ! output 3D result
end do
```
## Add function to read unstructured grid

```
call cg_iric_read_grid_nodecount(fid, node_count, ier)
call cg_iric_read_grid_cellcount(fid, cell_count, ier)
(allocate memory here)
call cg_iric_read_grid2d_coords(fid, x, y, ier)
call cg_iric_read_grid_triangleelements(fid, nodeids, ier) ! nodeids stores the IDs of nodes that consists triangles.
```

## Creating iric.f90

New iriclib contains iric.f90. It contains definition of iriclib interfaces for FORTRAN 90.
You can use it for the following objectives:
* Read it to check iriclib subroutine interface for FORTRAN
* Build solver with iric.f90. Compiler will show errors if the arguments are invalid, so it will be easier to find bugs.

### How to change solver source code

Add "use iric" where iriclib functions are used.
Remove "_f". New iriclib functions for FORTRAN 90 do not have suffix "_f".

For example like below:

```
subroutine write_cgns()
  use iric

  call cg_iric_write_sol_time(fid, time, ier)
  call cg_iric_write_sol_baseiterative_real(fid, "Discharge(m3s-1)", disch, ier)
end subroutine
```

### How to build solver

1. Compile iric.f90
2. Compile your source code
3. Build solver, by linking *.obj and iriclib.lib.

For example:
```
ifort iric.f90 /MD /c
ifort source.f90 /MD /c
ifort *.obj libs\iriclib.lib -o solver.exe
```

## Cleaning interface

