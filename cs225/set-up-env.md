On Your Own Machine
===================

by Tamara Nelson-Fromm, Jenny Chen, Brad Solomon

This guide will help you get started setting up an environment on your personal computer to let you work on coding projects and labs on your own machine. Choose one of the following three methods to achieve this: 1) work locally using a VM, or 2) work natively from your computer.

*   **Working locally with a VM**: you download a disk image and software required to emulate a standardized coding environment. Despite imitating a different architecture, you can still access and use the files stored on your own machine.
    *   _Pros_: Don’t need to worry about installing any tools (e.g., valgrind, gdb, VS code) on your main operating system. Don’t need a stable internet connection or worry about server capacity.
    *   _Cons_: Not every operating system can emulate a VM. Most VMs have limited hardware resources and are slower than a native installation. You have to download and install additional commercial software.
*   **Working natively**: you download code and tools onto your own machine before working. You run commands on your own machine’s environment during development.
    *   _Pros_: You only need internet connection at the beginning to fetch code, and during your development you can work offline. The process of setting up a text editor and working environment prepares your machine for future coding projects.
    *   _Cons_: Since your machine is very likely different from the testing environment used by others, you will need to ensure compatibility and performance on your setup.

Working with a VM
-----------------

### 1) Installing Docker

Docker is a lightweight container engine used to emulate OS-level virtual environments. For the purposes of this guide, it will serve as an all-in-one tool for your local VM as there are existing add-ons for running a container through VSCode.

To install Docker, use the appropriate operating system installation.

*   **For Windows / MacOS:**
    You can install Docker using [Docker Desktop](https://www.docker.com/products/docker-desktop). Be sure to run Docker Desktop once installed, as it has some ‘first-time setup’ in order to actually install Docker on your system.
*   **For Linux:**
    Depending on your Linux distribution and architecture, install the appropriate package using the following installation instructions: [Docker](https://docs.docker.com/engine/install/)

### 2) Installing VSCode

If you have not already installed VSCode, you are encouraged to download the software at the following link: [VSCode](https://code.visualstudio.com/download)

Once it is installed, you can find the Remote-Containers extension by either searching the marketplace or using the following link: [Remote-Containers](vscode:extension/ms-vscode-remote.remote-containers)

### 3) Create the Dockerfile

The Dockerfile describes the base image and modifications required for your development environment. Here is an example Dockerfile:

    FROM james9909/cs225-autograder:latest
    RUN yum install -y gdb
    ENTRYPOINT bash

To ‘install’ the Dockerfile correctly, make a new file with the above lines of text. Then save the file as ‘Dockerfile’ with no file extension and place it in the root directory of your project repo.

### 4) Create your ‘remote’ container

With the Remote-Container extension on VSCode, run the command ‘Remote-Container: Open Folder in Container’. You can do this by clicking on the bottom left-hand corner widget (the green ‘Open a Remote Window’ button) or by pressing F1 and typing the appropriate command.

The folder you want to open is your project repo – the first time you do this tell it to use ‘From ‘Dockerfile’. This option is only possible if you have successfully created the above Dockerfile in the correct location (inside the folder you are opening).

The first time you run this command it will take some time, as your computer will be creating a local VM container. In the future, telling VSCode to open up the folder will automatically reopen the correct image and be much faster!

If done correctly, you will be able to edit your local files using VSCode and run them using a VSCode terminal inside your local container.

Working Natively
----------------

Follow the guide for your own operating system.

### Windows

The Windows Subsystem for Linux (WSL) is a tool allowing Linux to run in Windows natively.

1.  Follow [Microsoft’s instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10) for installing WSL, choosing Ubuntu as the distribution.
2.  Continue following Microsoft’s instructions for [initializing your Ubuntu distribution](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro)
3.  Download the packages used for C++ by running the following command to install the packages we will be using:

    ```bash
    sudo apt-get update; sudo apt-get install clang-6.0 libc++abi-dev libc++-dev git gdb valgrind graphviz imagemagick gnuplot make
    sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-6.0 100
    sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-6.0 100
    sudo update-alternatives --install /usr/bin/llvm-symbolizer llvm-symbolizer /usr/bin/llvm-symbolizer-6.0 100
    ```

1.  If you’re using Ubuntu 20.04 and/or running into issues with standard library `include` statements:
    
    ```bash
    sudo apt-get install clang
    ```

#### Using your Windows Desktop in WSL/Ubuntu

When you start Ubuntu, your shell will begin in the Linux home directory. However, you will likely want to work with files that are inside of your Windows file system. By default, your `C:` drive is mounted at `/mnt/c`.

Some find it useful to create a shortcut to jump directly to your Windows Desktop:

*   Navigate to your Windows desktop within the Linux shell:

    ```bash
    cd /mnt/c/Users/
    cd <Your-User-Name-on Windows>  // Use `ls` to find the available users in green
    cd Desktop
    ```

*   In your Windows Desktop directory you just navigated to, run the following command to create a symbolic link (ex: a shortcut) from your Linux home directory to your Windows desktop to easily navigate there in the future:

    ```bash
    ln -s `pwd` ~/desktop
    ```

*   In the future when you launch WSL/Ubuntu, you can immediately jump to your Windows desktop by running `cd desktop`.

### Linux

You should make sure you have the following packages installed:

*   [Clang](http://clang.llvm.org/) and [libc++](http://libcxx.llvm.org/) and the libc++abi: The Clang compiler and the libc++ C++ standard library implementation. This provides all of the compiler Utilities. On most distros you will need to make sure you have `clang`, `libc++` and `libc++abi` (or similar) packages installed.
*   [Valgrind](http://valgrind.org/): A tool for finding memory leaks and general programming errors.
*   [Graphviz](http://www.graphviz.org/): Graph plotting tools used for assignments which display graphs and trees as images.
*   [GNUPlot](http://www.gnuplot.info/): Plotting tools used for assignments which display graphs and charts as images.
*   [GDB](http://www.gnu.org/software/gdb/): The GNU Debugger.

After installing the required packages, you should now be able to check out, build, and run assignments as described in their documentation.

#### Ubuntu >= 14.04

To get the packages you will need:

```bash
sudo apt-get update; sudo apt-get install clang-6.0 libc++abi-dev libc++-dev git gdb valgrind graphviz imagemagick gnuplot make
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-6.0 100
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-6.0 100
sudo update-alternatives --install /usr/bin/llvm-symbolizer llvm-symbolizer /usr/bin/llvm-symbolizer-6.0 

100
```

If you have a different version of clang installed, you might need to remove it first. Alternatively, if you don’t mind using a different version of clang, you can use the other version instead – just make sure to test your code thoroughly.

#### Arch

To get the packages you will need:

```bash
sudo pacman -Sy base-devel clang gdb valgrind graphviz imagemagick git gnuplot make
```

You will also need to install [libc++](https://aur.archlinux.org/packages/libc%2B%2B/) and [libc++-abi](https://aur.archlinux.org/packages/libc++abi) from the AUR.

### MacOS

Tools used on macOS will not always give results consistent with those used on other systems. Make sure to test your code thoroughly to ensure compatibility.

#### To install [Homebrew](https://brew.sh/): (You can skip this if you already have Homebrew installed)

In your terminal, (Applications->Utilities->Terminal) run:

```bash
xcode-select --install
```

to install the Xcode command line tools.

Next, we will install the [Homebrew Package Manager](https://brew.sh/) for macOS using the following command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

#### To install the necessary packages:

We need to install some tooling packages for future assignments. Run:

```bash
brew install ghostscript
brew install imagemagick
brew install graphviz
```

As you run each of these commands, it is recommended to follow Homebrew’s instructions for updating your PATH and compiler variables.

#### LLDB

LLDB is the default debugger for Xcode, so you should already have it installed by now. It is very similar to the GNU debugger, GDB. Here is a [LLDB cheatsheet](https://gist.github.com/ryanchang/a2f738f0c3cc6fbd71fa).

#### Valgrind

Valgrind might not be compatible with your version of MacOS. Please check whether it is compatible on [valgrind’s official website](https://valgrind.org/) before trying to install.

Homebrew can also be used to install Valgrind.

To do so, run:

```bash
brew edit valgrind
```

This will open your default code editor. In the opened file, change the URL in the `head` section from `https://sourceware.org/git/valgrind.git` to `git://sourceware.org/git/valgrind.git` and run the following:

```bash
brew update
brew install --HEAD valgrind
```


