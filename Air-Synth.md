# Welcome to the Air Synth wiki!

### Instructions for contributors
1. Instructions to setup the development environment can be found [here](#Setup-for-development).
2. Please read the [coding guidelines](https://github.com/Rapteon/air-synth/wiki/Coding-guidelines) in the Wiki before writing any code.

### Setup for development

#### Software prerequisites

Install the following:

##### On local machine

1. Code editor of your choice, although we prefer [VSCode](https://code.visualstudio.com/download) due good support for [C++](https://code.visualstudio.com/docs/languages/cpp) and [CMake](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
through extensions.  
It also allows opening files and folders on the Raspberry Pi using. See [remote SSH](https://code.visualstudio.com/docs/remote/ssh).
2. SSH

##### On remote machine (Raspberry Pi)

1. Code editor of your choice, but if you want to use remote SSH, please install VSCode using the command  
`sudo apt install code`.
2. Packages [listed here](https://gist.github.com/Rapteon/6d22f7112425aa4930a4756ba1a9d511)

#### Cloning the repository

Please ensure software prerequisites are satisfied and that these steps are followed on the Raspberry Pi.

1. Open a terminal. You can do this by SSH-ing into the Raspberry Pi.
2. Run `git clone https://github.com/Rapteon/air-synth.git`
3. Navigate to the checked-out directory. For example:    
`cd ~/Documents/air-synth`

#### Building the project

Follow steps 1 to 3 specified for [cloning the repository](#Cloning-the-repository) if you haven't  
done so yet. Then continue with the following.  

1. Create the `build` directory using: `mkdir build`.
2. Navigate to the `build` directory: `cd build`
3. Run CMake: `cmake ..`

**TODO More instructions necessary**
#### Hardware

TODO: Add circuit layout.