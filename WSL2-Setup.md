This is a guide under construction for setting up your WSL2 environment for Stable Diffusion.

# Why?

Why run on WSL2 when you can run on Windows? The main reasons for WSL2 on its own are as follows:
* You will have better performance due to optimizations from Triton (a 16% increase over native Windows on my 3090)
* Better software support on packages like Bitsandbytes and Triton are either only on Linux or update more frequently on Linux

We will also be setting up Conda for better managing your Python environments.  When using AUTOMATIC1111's webui alongside Kohya-ss and possibly other utilities using the default venv arrangement, you may end up installing several copies of large machine learning libraries like Pytorch, which is a bit of a waste of drive space.  Conda has a few advantages:
* Packages on Conda's repositories can often be downloaded and installed much faster since Conda will download packages in parallel.
* Conda centrally manages your Python environments and will **hardlink shared packages** -- this means that if two packages with the same version are in different Conda environments, it will only take up one package's worth of space no matter how many environments it is installed on.  Note that this will only work on packages installed by Conda and not those installed by Pip.  Fortunately, most of the biggest offenders (namely Torch and its CUDA/CuDNN libraries) are available on Conda!
* Conda will be active system-wide.  You will be able to activate a Conda environment from the moment you start a WSL2 terminal by simply typing `conda activate <your environment name>`.  For added convenience, we can also set it up to jump to the root directory of whatever utility that environment is for when we activate the environment -- so starting AUTOMATIC1111 might be as simple as `conda activate automatic` and `./webui.sh`. 
