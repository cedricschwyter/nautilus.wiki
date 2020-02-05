# Installation

## Dependencies

You must have the Vulkan SDK installed and added to your PATH environment variable on Windows systems for the installation process to work. CMake will not find Vulkan otherwise.

The project further depends on libraries like GLFW, SDL2, SDL2_image, GLM and IMGUI.

## Linux

The project comes with an install script for Linux systems. It offers support for Debian, Fedora and Arch/Manjaro. Download and run the installer:

    wget d3psi.net/nautilus-install.sh && sudo bash nautilus-install.sh

## Windows

Generate the Visual Studio build files with CMake. Download and install the CMake GUI from [their official website](cmake.org/download). Clone the repository and initialize all submodules by either cloning the repository recursively

    git clone --recursive https://github.com/D3PSI/nautilus.git

or manually initializing the necessary submodules:

    git submodule update --init --recursive

Then generate the Visual Studio build files, either via the command line:

    cmake -G "Visual Studio 16 2019" nautilus/

or the GUI by specifying the project root directory as the source directory and the `bin/` folder in the project root directory as the output directory. Click configure and then generate. If there are any errors, make sure you have all the [dependencies](#dependencies) installed correctly.

Open the generated Visual Studio solution file in Microsoft Visual Studio, change the configuration to Release and the architexture to x64. You should now be able to build and run the examples.

## macOS

Currently and in the near future, there will be no official support for macOS.
