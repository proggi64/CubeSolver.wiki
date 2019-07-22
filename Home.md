CubeSolver is a Java project that solves a Magic Cube. Currently it has no useful user interface, so it may be used as a library for own projects.

The code is completely documented with JavaDoc. A good starting point to understand its API is the **YellowCornersOrientationStepTest** unit test.

The code is separated into two main parts:
* The cube model (de.webkasi.cube)
* The solution algorithms (de.webkasi.cube.solver)

The cube model consists of the static model **Cube** and the dynamic movements in **CubeFaceRotator**.

The solution is separated into single steps. These steps implement the simple Layer-by-Layer algorithm with currently no optimisations. The steps have to be applied in a given order, as it can be seen in the **YellowCornersOrientationStepTest**. The solution steps are recorded in an instance of the **CubeFaceRotationRecords** class, which can be converted into a human-readable string by the **SpeedCubeNotationWriter** class.