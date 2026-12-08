# Programming with OpenFOAM

Lecture materials and practice exercises for engineering students at the
Institute of Technology, University of Kashmir. The course introduces
computational fluid dynamics (CFD) through OpenFOAM case setup, C++ programming
concepts, and post-processing in ParaView.

## Start here

1. Open the [Programming with OpenFOAM lecture slides on Canva](https://canva.link/mst4krt0ya6ybvi).
2. Review the case structure below and locate each folder in your first case.
3. Run the original case and save a plot of the result.
4. Change one input, rerun the case, and explain how the result changes.

The classroom examples use **OpenFOAM v2412**. Check the OpenFOAM version
specified for each case before running it.

## Course outline

| Unit | What you will learn |
| --- | --- |
| **1. OpenFOAM fundamentals** | Understand the CFD workflow, navigate a case, and identify its mesh, fields, and solver. |
| **2. Mesh generation** | Read `blockMeshDict`, identify vertices and boundary patches, and generate and check a mesh. |
| **3. Fields and boundary conditions** | Read velocity and pressure field files, set initial conditions, and assign inlet, outlet, and wall boundary conditions. |
| **4. C++ for OpenFOAM** | Work with variables, functions, and types such as `scalar`, `vector`, `volScalarField`, and `volVectorField`. |
| **5. Time-dependent boundary conditions** | Use the current simulation time in a `codedFixedValue` boundary condition to prescribe a changing velocity or temperature. |
| **6. Post-processing in ParaView** | Display fields, adjust the colour scale, plot values along a line, and animate transient results. |

## OpenFOAM case structure

| Folder | What to look for |
| --- | --- |
| `0/` | Initial and boundary conditions for fields such as velocity `U`, pressure `p`, and temperature `T` where applicable. |
| `constant/` | Physical properties, model settings, and the generated mesh in `polyMesh/`. |
| `system/` | Run controls in `controlDict`, discretization schemes in `fvSchemes`, solver settings in `fvSolution`, and `blockMeshDict` for cases using `blockMesh`. |

## Run your first case

Open a terminal with OpenFOAM loaded. Navigate to the case directory, the
folder containing `0/`, `constant/`, and `system/`.

For an introductory case configured for `blockMesh` and `icoFoam`, run:

```bash
blockMesh
checkMesh
icoFoam
paraFoam
```

Review the `checkMesh` output before starting the solver. For other cases,
use the solver specified in the exercise instructions.

In ParaView, select the case in the **Pipeline Browser**, click **Apply**,
and choose the field to display. Select `U` and **Magnitude** to view speed.
Click **Play** to animate the saved time steps.

## Worked examples and student practice

| Example | What to do | What to submit |
| --- | --- | --- |
| **Oscillating pipe flow** | Run the case and use **Plot Over Line** across the pipe at two saved times. | A velocity profile at each time and a short comparison. |
| **Periodic inlet velocity** | Apply `U(t) = 2 + 0.5 sin(2πt)` m/s as the inlet speed. Plot the prescribed speed over two periods. | A labelled plot showing the minimum, maximum, and period. |
| **Time-dependent wall temperature** | Apply `T(t) = 350 + 10 sin(0.5t)` K in a case that solves for temperature. View `T` in ParaView using a fixed colour range of 340–360 K. | Temperature contours at two times with a short explanation of the differences. |

## If a case fails to run

| Problem | What to check |
| --- | --- |
| `blockMesh: command not found` | Check that the OpenFOAM environment is loaded in the current terminal. |
| A boundary patch is missing | Compare patch names in the mesh with the names under `boundaryField` in the files in `0/`. |
| ParaView shows only the initial time | Check whether the solver ran long enough to write results. Review `endTime` and the write settings in `system/controlDict`. |

## Instructor

**Dr. Junaid Hassan Masoodi**  
Department of Mechanical Engineering  
Institute of Technology, University of Kashmir