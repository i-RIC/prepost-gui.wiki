# Meeting agenda

* iRIC v4 status
  * Bug of post2d and post3d window is fixed, by replacing QVTKWidget with QVTKOpenGLNativeWidget.
  * Function of post2d bird's eye window updated.
  * Tutorial of Nays2DH can be finished.
  * Translations updated correctly. Thank you!

Deprecated. VTK 8.1 deprecated QVTKWidget, and advice to migrate to QVTKOpenGLNativeWidget.

* Bugs:
  * When there is no grid and geographic data is edited, when user tries to run solver, warning message to map geographic data is shown
  * Fix bug that opening ex3.zip cause crash. sol->readValueNames(&names) cause crash.
    1. Open the project in version 3, and run FaSTMECH
    2. Save the project
    3. Open the project in version 4 -> crash

    * When run with version 4, it has no problem.
    https://github.com/i-RIC/prepost-gui/issues/1019

* Next tasks:
  * Release iRIC v4 beta: 2022 June?
  * Kazutake and I will support developers in Japan to migrate solvers from v3 to v4, by updating calls of iriclib functions.
  * Update .github/workflow/build.yml. Refer to solver.cap repository to know how to fix.
  * Update .github/workflow/build to cache Intel Fortran to speed up. Refer to solver.cap repository.

* TODO: set kskinoue0612_json_pw in https://github.com/i-RIC/prepost-gui/blob/develop_v4/appveyor.yml

* Registering myself to orcid

  * Migrating FaSTMECH and SToRM
    * SToRM currently does not use iriclib?

* Next meeting schedule
  * May 10th 18:00 in Colorado 
  * May 11th 9:00 in Tokyo


