# Bug fixes

The following bugs are fixed recently.

https://github.com/i-RIC/prepost-gui/issues?q=is%3Aissue+is%3Aclosed+closed%3A%3E2022-04-10+label%3Abug+

Kazutake and I had a web meeting to check it with iRIC (develop), and I am going to merge the branches to master in a few days.

# iRIC v4 problems:

* On Scott's PC, when built with Qt 5.15, the buttons are now shown properly. It is fixed when high DPI setting is changed.
* On AWS EC2 (with T3.large instance type) with clean Windows 10, when built with Qt 5.15, the whole window of iRIC becomes white, and nothing is displayed. Maybe because T3.large instance type does not have GPU?

* Multiple grids in solver solution (both 2d and 3d) breaks iriclib_v4 see https://github.com/i-RIC/iriclib_v4/issues/31.

# iRIC-MI

# TODO

* Update .github/workflow/build.yml, by refering solver.cap repository
* Support solver developers in Japan to migrate solvers from v3 to v3.
* Release iRIC v4 beta: 2022 July?

## Scott -- Miscellaneous

* book on Qt file handling/object model 
