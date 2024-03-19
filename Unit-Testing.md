## Table of Contents
- [Building the Linux Environment using Docker](#building-the-linux-environment-using-docker)
- [Compiling and Running Unit Tests](#compiling-and-running-unit-tests)
- [Cleaning Build Files](#cleaning-build-files)
- [Good to Know](#good-to-know)
- [Official Docs](#official-docs)


## Building the Linux Environment using Docker

First, install [Docker Desktop](https://www.docker.com/products/docker-desktop/). Creating an account is not necessary for our use case.

```
cd ./Firmware
```

Build the docker image using the Dockerfile:
```
docker build -t ubuntu-tests-image ./Tests
```

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/0029bef5-44ca-455f-894b-4bf8f995d6d0)


Using the image, create a container, start the container, and mount the volume to the project:
- Note that this command must be used at the shared parent directory of both `Tests/` and the firmware.
- Execute this specific command in command prompt, _not_ git bash. Git bash somehow alters the path and causes an error.
```
docker run -itd --name shifter-test-container -v .:/Firmware ubuntu-tests-image
```

Attach the image's terminal input/output to yours:
```
docker attach shifter-test-container
```

The first two commands only have to be done once. Your host PC will store the docker image and docker container.
To use the docker Linux environment in a later session, simply use the `attach` command and repeat the steps below.

## Compiling and Running Unit Tests
Once you are running in the container, move into the unit testing directory:
```
cd Firmware/Tests
```

Use CMake to generate a build system:
- Specify Ninja as the build system with the `-G` flag. Omitting this flag will default to using Make for the compilation process, which is slower than Ninja.
- Specify the path to the source code to be built with the `-S` flag.
- Specify the path for storing the build output (cache, executable, etc.)
  - Creates the `Firmware/Tests/build` folder if it does not exist.
  - This is where configurations for the Ninja build system are stored.
  - This command needs to be used only when you need to create this folder.
```
cmake -G "Ninja" -S . -B ./build
```

For compiling, move into the new folder (your build system environment). From here on out, we only need to use Ninja commands.
```
cd build
```


Compile the GoogleTest framework and our unit tests:
- Ninja detects when the shell terminal is used and automatically overwrites the same terminal line. To see a multi-line output of the order in which the files are being built, concatenate and print the output using `cat`. That is, use the `ninja | cat -` command instead.
- If seeing every detail of the output is necessary, use `ninja -v` to enable verbose (ugly, but informative) output.
- Otherwise, the below command will show the build output in only one line.
```
ninja
```

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/4ea287ef-a06f-44d3-93a6-6acccbafecdf)


Run the resulting executable:
```
./shifter-unit-tests
```

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/e354348f-db20-4aaa-9e6e-ad6d6278d5b2)

## Cleaning Build Files
Sometimes, a "clean build is necessary." That is, to clean (remove all "dirty" or old build files) and re-build from scratch. You only need two commands:
```
ninja clean
ninja
```

If there is any doubt of whether absolutely everything is removed (such as cached files), you can manually delete the `./build` folder and re-run the `cmake` command to recreate it with new build system configurations.

When you are done, type `exit` to leave the container.

## Good to Know
It is worth noting that building with `make` instead of `ninja` more explicitly shows how a file is compiled to a target link library. That is, the output shows the `hello_tests.cc` was built and linked into the `daq-unit-tests` target link library (executable). This more accurately reflects the `CMakeLists.txt` file and may be helpful to keep in mind when adding more files to be linked.

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/7bfa0a22-5901-4b56-baa7-e9c8b239650a)

To see a graph of how the unit tests source code is built into the resulting executable:
- Install `graphviz` for its `dot` command.
- Generate the graph as a .png file.
- The .png file will be stored in the `./build` folder.
- You may have to zoom in.
```
sudo apt-get install -y graphviz
ninja -t graph daq-unit-tests | dot -Tpng -ograph.png
```

![image](https://github.com/DallasFormulaRacing/DataAcquisition2.0/assets/71054319/4b499e21-9188-4d72-b059-cdc8afe22e99)

## Official Docs
- [Docker](https://docs.docker.com/get-started/overview/)
- [Google Test](https://google.github.io/googletest/)
- [CMake](https://cmake.org/cmake/help/latest/index.html)
- [Ninja](https://ninja-build.org/manual.html)
