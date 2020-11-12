# Windows
1. Install the latest version of anaconda from the [Anaconda](https://www.anaconda.com/). You need a **32-bit** version with **python 3**.
1. Create a virtual environment with python 3.7. To do this, start **Anaconda Prompt** and run command `conda create -n <env name> python=3.7`.
1. Download the latest version of the pscan2 library from the [PSCAN2](http://pscan2sim.org/index.html). To install the library, change the working folder to the folder with the archive. Example:`cd C:\Users\GD-go\Downloads`. After that, install the library with the command `conda install -n <env name> <archive name>`. Then we recommend to update all related libraries with the command `conda update -n <env name> pscan2`.
1. Next, you need to install the following libraries in the same way: pyqt, pyqtgraph, scipy, ply. Example: `conda install -n <env name> pyqt`.
1. For comfortable work and making corrections, we also recommend installing Spyder with the command `conda install -n <env name> spyder`.
1. Download and unpack the latest PSCAN2 from this repository.
1. Activate the environment with the command `conda activate <env name>` and start Spyder with the command `spyder`. Use it to run the PSCAN2.py from the unpacked archive.
1. PSCAN2 can be run without Spyder. To do this, you need to activate the environment with the command `conda activate <env name>` and execute the command `python <path to PSCAN2.py>`. Example: `python C:\Users\GD-go\Downloads\PSCAN2alpha\PSCAN2.py`