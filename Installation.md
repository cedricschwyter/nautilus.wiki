# Installation

## Dependencies

You must have the Vulkan SDK installed and added to your PATH environment variable on Windows and macOS systems for the installation process to work. CMake will not find Vulkan otherwise.

The project further depends on libraries like ASSIMP, GLFW, GLM, irrklang and IMGUI, which are installed through your systems package manager if possible or compiled with the project itself. They are mostly included in the repository as a submodule, making dependency management really easy. The project is thus fully cross-platform (at least amongst the platforms that support the API's)

## Linux

The project comes with an install script for Linux systems. It offers support for Debian, Fedora and Arch/Manjaro. Download and run the installer:

    git clone https://github.com/D3PSI/nautilus.git
    cd nautilus/
    sudo bash nautilus-install.sh

## Windows

Generate the Visual Studio build files with CMake. Download and install the CMake GUI from [their official website](cmake.org/download). Clone the repository and initialize all submodules by cloning the repository recursively:

    git clone --recursive https://github.com/D3PSI/nautilus.git

Then generate the Visual Studio build files, either via the command line:

    cmake -G "Visual Studio 16 2019" -S nautilus/ -B nautilus/build

or the GUI by specifying the project root directory as the source directory and the `build/` folder in the project root directory as the output directory. Click configure and then generate. If there are any errors, make sure you have all the [dependencies](#dependencies) installed correctly.

Open the generated Visual Studio solution file in Microsoft Visual Studio, change the configuration to Release and the architexture to x64. You should now be able to build and run the examples which can be found in `build/bin/`.

## macOS

For macOS you can also run the integrated installer from the repository after cloning, just like the [Linux installation instructions](#linux) say:

    git clone https://github.com/D3PSI/nautilus.git
    cd nautilus/
    bash nautilus-install.sh

**SUPPORT ON MACOS IS EXPERIMENTAL!** You may very well run into issues with linking libraries such as GLFW or the Vulkan MoltenVK libaries. Just a heads up that there is **no official support for macOS**. You are responsible to make it work on your own. The precompiled binaries for example (the ones you can download from the GitHub Releases) do not include GLFW dynamic libraries and ASSIMP and Vulkan/MoltenVK libraries. You must thus install these on your own if you intend to run the precompiled examples.
