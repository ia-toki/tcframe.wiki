This page will help you set up your local environment for **tcframe** development.

1. Install `gcc` >= 4.8. Make sure you have both `g++` and `gcov` installed with the same version.
1. Install CLion.
1. Clone this repository.
1. Import **tcframe** project by importing its `CMakeLists.txt` file.
1. Open **Preferences** -> **Build, Execution, Deployment** -> **CMake**, then add the following settings:
   ![](https://github.com/tcframe/tcframe/blob/master/docs/_static/tcframe-clion.png)
1. To verify your setup, run the unit tests via **Run** -> **Run...** -> **tests**. Verify that all tests passed.
1. You're all set!