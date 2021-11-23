# How to build OpenVINO™ ARM CPU plugin

OpenVINO™ ARM CPU plugin is not included in Intel® Distribution of OpenVINO™. To use the plugin, it should be built from source code.

### Approach #1: build OpenCV, OpenVINO™ and the plugin using pre-configured Dockerfile (cross-compiling, the preferred way)
OpenVINO™ and ARM CPU plugin could be built in Docker* container for 32-bit Debian* [Stretch](Dockerfile.RPi32_stretch),
[Buster](Dockerfile.RPi32_buster) and [64-bit](Dockerfile.RPi64_bionic) Ubuntu*:

1. Clone `openvino_contrib` repository:
```
git clone --recurse-submodules --single-branch --branch=master https://github.com/openvinotoolkit/openvino_contrib.git 
```
2.  Go to plugin directory:
 ```
cd openvino_contrib/modules/arm_plugin
```
3. Build a Docker* image:
```
docker image build -t arm-plugin -f Dockerfile.RPi32_buster .
```
4. Build the plugin in Docker* container:

Build process is performed by `/armplg_build.sh` script executed inside `/armcpu_plugin` directory (default container command to execute).
All intermediate results and build artifacts are stored inside working directory.

So one could either mount the whole working directory to get all results stored outside of the container:
```
mkdir build
docker container run --rm -ti -v $PWD/build:/armcpu_plugin arm-plugin
```
or export only the archive with artifacts:
```
docker container run --rm -ti --tmpfs /armcpu_plugin:rw -v $PWD:/remote \
                     arm-plugin sh -c "sh /armplg_build.sh && cp ./OV_ARM_package.tar.gz /remote"
```
> **NOTE**: There are a few environment variables that control `/armplg_build.sh` script execution.
>
> * *BUILD_JOBS* controls number of threads for simultaneous compilation
> * *BUILD_TYPE* controls Debug/Release configuration (Release by default)
> * *UPDATE_SOURCES* controls sources retrievement
>   - *clean*  - don't reload sources if already loaded, just clean build folders (default)
>   - *reload* - delete all loaded sources and retrieve them again
>   - *check*  - don't reload or cleanup sources
> * *WITH_OMZ_DEMO* builds C++ Open Model Zoo demos (ON by default)
6. Extract the archive to target ARM platform

### Approach #2: build OpenVINO™ and the plugin without OpenCV using Docker* (cross-compiling)

1. Clone `openvino` and `openvino_contrib` repositories:
```
git clone --recurse-submodules --single-branch --branch=master https://github.com/openvinotoolkit/openvino.git 
git clone --recurse-submodules --single-branch --branch=master https://github.com/openvinotoolkit/openvino_contrib.git 
```
2. Build `ie_cross_armhf` image by performing the 3rd and the 4th steps of [the guideline].
3. Run Docker* container with mounted both `openvino` and `openvino_contrib` repositories:
```
docker container run --rm -it -v /absolute/path/to/openvino:/openvino \
                     -v /absolute/path/to/openvino_contrib:/openvino_contrib ie_cross_armhf /bin/bash 
```
The next commands of the procedure need to be run in `ie_cross_armhf` container.  
4. Install scons in the container:
```
apt-get install scons
```
5. Go to `openvino` directory:
```
cd openvino
```
6. Prepare a build folder:
```
mkdir build && cd build
```
7. Build OpenVINO™ with ARM plugin:
```
 cmake -DCMAKE_BUILD_TYPE=Release \
       -DCMAKE_TOOLCHAIN_FILE="../cmake/arm.toolchain.cmake" \
       -DTHREADING=SEQ \
       -DIE_EXTRA_MODULES=/openvino_contrib/modules \
       -DBUILD_java_api=OFF .. && make
```

As soon as `make` command is finished you can find the resulting OpenVINO™ binaries in the `openvino/bin/armv7l/Release` and the plugin `libarmPlugin.so` in `openvino/bin/armv7l/Release/lib`.

### Approach #3: build OpenVINO™ and the plugin without OpenCV on ARM platform (native compiling)
In order to build the plugin, you must prebuild OpenVINO™ package from source using [this guideline](https://github.com/openvinotoolkit/openvino/wiki/BuildingCode#building-for-different-oses).

Afterwards plugin build procedure is as following:

1.  Install necessary build dependencies:
```
sudo apt-get update  
sudo apt-get install -y git cmake  scons build-essential
```
2. Clone `openvino_contrib` repository:
```
git clone --recurse-submodules --single-branch --branch=master https://github.com/openvinotoolkit/openvino_contrib.git 
```
3.  Go to plugin directory:
 ```
cd openvino_contrib/modules/arm_plugin
```
4.  Prepare a build folder:
```
mkdir build && cd build
```
5.  Build plugin:
```
cmake -DInferenceEngineDeveloperPackage_DIR=<path to OpenVINO package build folder> -DCMAKE_BUILD_TYPE=Release .. && make
```
> **NOTE**: Use `-DARM_COMPUTE_SCONS_JOBS=N` cmake flag to speedup building of ArmCompute library via N simultaneously executed build jobs.
