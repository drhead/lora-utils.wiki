This is a guide under construction for setting up your WSL2 environment for Stable Diffusion.

# Why?

Why run on WSL2 when you can run on Windows? The main reasons for WSL2 on its own are as follows:
* You will have better performance due to extra optimizations only available on Linux (a 16% increase over native Windows on my 3090)
* Better software support on packages like Bitsandbytes and Triton, which are either only on Linux or update more frequently on Linux

We will also be setting up Conda for better managing your Python environments.  When using AUTOMATIC1111's webui alongside Kohya-ss and possibly other utilities using the default venv arrangement, you may end up installing several copies of large machine learning libraries like Pytorch, which is a bit of a waste of drive space.  Conda has a few advantages:
* Packages on Conda's repositories can often be downloaded and installed much faster since Conda will download packages in parallel.
* Conda centrally manages your Python environments and will **hardlink shared packages** -- this means that if two packages with the same version are in different Conda environments, it will only take up one package's worth of space no matter how many environments it is installed on.  Note that this will only work on packages installed by Conda and not those installed by Pip.  Fortunately, most of the biggest offenders (namely Torch and its CUDA/CuDNN libraries) are available on Conda!
* Conda will be active system-wide.  You will be able to activate a Conda environment from the moment you start a WSL2 terminal by simply typing `conda activate <your environment name>`.  For added convenience, we can also set it up to jump to the root directory of whatever utility that environment is for when we activate the environment -- so starting AUTOMATIC1111 might be as simple as `conda activate automatic` and `./webui.sh`. 

WSL2 is able to use your computer's resources more or less the same as if it were its own.  The only major discrepancy is with file I/O between WSL2's virtual drive and drives that are mounted in Windows (all accessible through `/mnt/<drive letter>/`, e.g. `/mnt/c/`).  WSL2 uses 9P for this, and the kernel that comes with it has a very inefficient implementation that slows file I/O significantly, so if you are working with your tools on your Windows drives and not within the virtual drive for WSL2 (which you likely want to do for various reasons) you will experience slowdown.  There is already a much more efficient implementation in newer builds of the Linux kernel, but to get this in WSL2 you have to download the WSL2 kernel source, manually patch it, and compile it.  I have a compiled kernel available.

# Getting Started

## Installing Windows Subsystem for Linux

We need to install WSL2.

Firstly, I **highly recommend** downloading [Windows Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701) from the Microsoft Store.  If you are using Windows 11, you already have it and it is already your default command processor.  It offers some very nice features that are extremely helpful for using WSL2, namely being able to open multiple terminal applications of different types on different tabs (e.g. you can open Command Prompt in one, Powershell in another, and also a WSL2 session).  It also adds an Explorer context menu item to open a terminal in a directory, which is a huge time saver.  It is infinitely superior to the regular Command Prompt or default Powershell in every single way, it is the best feature of Windows 11, and it is available for Windows 10.

Once you have that, the first thing you should do is install WSL2.

This is a **long and complicated process**.

1. Open Terminal as administrator (Right click -> "Run as Administrator")
2. Type `wsl --install` and press Enter.

This assumes you haven't installed WSL before -- if you have, refer to [this article](https://learn.microsoft.com/en-us/windows/wsl/install) for instructions more specific to your environment.  Once you do this, WSL2 should be installed.  If everything went right, when you hit the down arrow near the New Tab button in Terminal, you should see that a new option appeared.  Opening a new tab with that profile will launch a terminal for WSL2.

## Installing Anaconda

TODO

# Using WSL2 for Stable Diffusion

## (Optional) 9P Kernel patch for fixing host file I/O

### Easy way: Use my precompiled version

TODO

### Hard way: Try to apply the patches and build it yourself

TODO

## Setting up Conda environments

TODO


