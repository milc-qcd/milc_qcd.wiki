## Building the MILC Code

The MILC code includes many applications and utilities. The typical build approach is to build only what is needed, so the general process is as follows:

1. (Optional) Build and install dependencies such as QIO, QMP, QUDA, GRID, LAPACK, PRIMME

2. Download MILC. Generally, you'll want to use the `develop` branch of MILC:
```
git clone --branch develop https://github.com/milc-qcd/milc_qcd
```

3. Select the MILC application and target you wish to build. The list of available targets for a given application can be seen in the `Make_template` in the application directory

4. Add and edit a `Makefile`. An example `Makefile` is included in the top-level milc_qcd directory, so one can do:
```
cd milc_qcd/[application_directory]
cp ../Makefile .
```
   
Edit the `Makefile` as needed or set desired variables via the `make` command in the next step. The default `Makefile`will build with the gnu compiler for double precision and scalar running (no OpenMP, MPI, or GPU). The default optimization and debug flags are `-O3 -g`.

5. Build the target
```
make [target]
```

In the next subsections, we give more detailed instructions on building for scalar (no communication), MPI, or GPU. As an example, we will build the `ks_spectrum_hisq` target of the `ks_spectrum` application.

Note: Sample build and run scripts for different systems can be found in [milc_qcd/systems](https://github.com/milc-qcd/milc_qcd/tree/develop/systems).

## Building for Scalar

As an example, we show how to build the `ks_spectrum_hisq` target for scalar running. Assuming you have downloaded the `milc_qcd` repository, go to the application directory `ks_spectrum` and copy the top-level `Makefile`:
```
cd milc_qcd/ks_spectrum
cp ../Makefile .
```
Compile the target:
```
MY_CC=gcc \
MY_CXX=g++ \
OPT="-O3 -Ofast -g" \
LDFLAGS="-g " \
PRECISION=2 \
KSCGMULTI="-DKS_MULTICG=HYBRID " \
CTIME="-DNERSC_TIME -DCGTIME -DFFTIME -DFLTIME -DGFTIME -DREMAP -DPRTIME -DIOTIME -DGS_TIME" \
make -j 1 ks_spectrum_hisq
```
Once compilation has finished, try a test run with a sample lattice:
```
cd test
./../ks_spectrum_hisq ks_spectrum_hisq.fpi.2.sample-in
```

## Building QMP and QIO

For parallel running, MILC requires the QMP and QIO libraries.

To download and install QMP, you can use a script like:
```
# Where to build it
USQCD_BUILD=`pwd`
cd ${USQCD_BUILD}

# Download QMP
mkdir -p qmp-src; cd qmp-src; git clone https://github.com/usqcd-software/qmp.git; cd ..

# Set MPI compilers
export CC=mpicc
export CXX=mpicxx

# Build QMP
mkdir -p build/qmp; cd build/qmp
../../qmp-src/qmp/configure \
     --prefix=${USQCD_BUILD}/build/qmp/qmp \
     --with-qmp-comms-type=MPI \
     CFLAGS="-O3"
make
make install
cd ../../
```
If the build fails, it may be necessary to run `autoreconf -fi` in the `qmp-src/qmp` directory and then trying `make` and `make install` again.

To download and install QIO, you can use a script like:
```
# Where to build it
USQCD_BUILD=`pwd`
cd ${USQCD_BUILD}

# Download QIO
mkdir -p qio-src; cd qio-src; git clone --recursive https://github.com/usqcd-software/qio.git;
cd qio
bash autogen.sh
cd ../..

# Set MPI compilers
export CC=mpicc
export CXX=mpicxx

# Build QIO
mkdir -p build/qio; cd build/qio
../../qio-src/qio/configure \
     --prefix=${USQCD_BUILD}/build/qio/qio \
     CFLAGS="-O3" \
     --with-qmp=${USQCD_BUILD}/build/qmp/qmp \
     --enable-qmp-route
make
make install
cd ../../
```
Note that QIO depends on QMP, so QMP must be build first. Also, when cloning the QIO repository, it is necessary to use a recursive clone to get the QIO dependencies.

## Building for Parallel (CPU)

As an example, we show how to build the `ks_spectrum_hisq` target for parallel running. This assumes that you have already build QMP and QIO and have downloaded the `milc_qcd` repository. Start by going to the application directory `ks_spectrum` and copying the top-level `Makefile`:
```
cd milc_qcd/ks_spectrum
cp ../Makefile .
```
Next, compile the target:
```
MY_CC=mpicc \
OPT="-O3 -Ofast -g" \
LDFLAGS="-g " \
PRECISION=2 \
MPP=true \
OMP=true \
WANTQIO=true \
WANTQMP=true \
QIOPAR=${USQCD_BUILD}/build/qio/qio \
QMPPAR=${USQCD_BUILD}/build/qmp/qmp \
CGEOM="-DFIX_NODE_GEOM -DFIX_IONODE_GEOM" \
KSCGMULTI="-DKS_MULTICG=HYBRID " \
CTIME="-DNERSC_TIME -DCGTIME -DFFTIME -DFLTIME -DGFTIME -DREMAP -DPRTIME -DIOTIME -DGS_TIME" \
make -j 1 ks_spectrum_hisq
```

## Building for GPU (QUDA)

Note: When building for GPU, we also build for OpenMP (typically) and MPI (necessarily) since the communication with GPUs is performed over MPI.

The QUDA library [GitHub - lattice/quda: QUDA is a library for performing calculations in lattice QCD on GPUs.](https://github.com/lattice/quda) provides support for GPU computations, and it should be built before attempting to build your MILC target. Instructions for obtaining and building QUDA can be found at the QUDA wiki [Home · lattice/quda Wiki · GitHub](https://github.com/lattice/quda/wiki), but we repeat here the typical approach:

Download the develop branch of QUDA:

```
git clone --branch develop https://github.com/lattice/quda.git
```

We want to build QUDA in a separate `build` directory, so do:

```
mkdir build; cd build
```

Set compile options and build QUDA:

```
cmake ../quda -DCMAKE_BUILD_TYPE=RELEASE \
    -DCMAKE_INSTALL_PREFIX=`pwd`/usqcd \
    -DQUDA_GPU_ARCH=sm_80 \
    -DQUDA_DIRAC_DEFAULT_OFF=ON -DQUDA_DIRAC_STAGGERED=ON \
    -DQUDA_FORCE_HISQ=ON -DQUDA_MULTIGRID=OFF -DQUDA_SMEAR_GAUSS_TWOLINK=ON \
    -DQUDA_QMP=ON -DQUDA_QIO=ON -DQUDA_DOWNLOAD_USQCD=ON \
    -DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=CC \

make -j 32
make install
```

Here, we compile QUDA with 32 threads (`make -j 32`), since compilation with a single thread would take a long time. With the flags `-DQUDA_QMP=ON -DQUDA_QIO=ON -DQUDA_DOWNLOAD_USQCD=ON`, the SciDAC packages QIO and QMP will be automatically downloaded and included. The `-DQUDA_GPU_ARCH=sm_80` compiles QUDA for A100 GPUs. This should be changed if you are compiling for a different GPU architecture. For more details see [MILC with QUDA · lattice/quda Wiki · GitHub](https://github.com/lattice/quda/wiki/MILC-with-QUDA#obtaining-and-compiling-quda).

Once QUDA is compiled and installed, you are ready to compile your MILC application. We assume the MILC code is downloaded to a directory `milc_qcd`. Make sure you're in the latest develop branch:

```
cd milc_qcd/milc_qcd
git checkout develop
git pull
```

Move into the application directory, copy the default `Makefile` into the directory, and prepare for a clean build:

```
cd ks_spectrum
cp ../Makefile .
make clean
```

Next, edit the `Makefile` variables and compile. The easiest way to do this is via a script like:

```
# Set paths
CUDA_PATH_TMP=`which nvcc`
CUDA_HOME=${CUDA_PATH_TMP/\/bin\/nvcc/}
QUDA_BUILD=`pwd`/build
USQCD_BUILD=${QUDA_BUILD}/usqcd

# Edit Make variables and compile
MY_CC=cc \
MY_CXX=CC \
GPU_ARCH="nvidia" \
OFFLOAD="CUDA" \
OPT="-O3 -Ofast -g" \
LDFLAGS="-g " \
CUDA_HOME=${CUDA_HOME} \
QUDA_HOME=${QUDA_BUILD} \
WANTQUDA=true \
WANT_FN_CG_GPU=true \
WANT_FL_GPU=true \
WANT_GF_GPU=true \
WANT_FF_GPU=true \
WANT_MIXED_PRECISION_GPU=2 \
PRECISION=2 \
WANT_GAUGEFIX_OVR_GPU=true \
WANT_GSMEAR_GPU=true \
MPP=true \
OMP=true \
WANTQIO=true \
WANTQMP=true \
QIOPAR=${USQCD_BUILD} \
QMPPAR=${USQCD_BUILD} \
CGEOM="-DFIX_NODE_GEOM -DFIX_IONODE_GEOM" \
KSCGMULTI="-DKS_MULTICG=HYBRID " \
CTIME="-DNERSC_TIME -DCGTIME -DFFTIME -DFLTIME -DGFTIME -DREMAP -DPRTIME -DIOTIME -DGS_TIME" \
make -j 1 ks_spectrum_hisq
```

The script above assumes an NVIDIA environment. Some variables will need adjustment if running on AMD GPUs. This also assumes compiler variables `cc` and `CC` are defined on the system and point to MPI compilers. On some systems, these may be replaced by `mpicc` and `mpiCC` or `mpic++`.

## Compile Macros for GPU Builds

* `WANTQUDA`: (true/false) Whether to compile with the QUDA library
* `WANTGRID`: (true/false) Whether to compile with the Grid library
* `WANTHADRONS`: (true/false) Whether to compile with the Hadrons library
* `WANT_CL_BCG_GPU`: (true/false) Whether to perform clover inversions on GPU
* `WANT_FN_CG_GPU`: (true/false) Whether to perform CG inversions on GPU
* `WANT_GA_GPU`: (true/false) Whether to compute gauge action on GPU
* `WANT_GF_GPU`: (true/false) Whether to compute the gauge force on GPU
* `WANT_FL_GPU`: (true/false) Whether to compute the fermion links (e.g. fat links and long links) on GPU
* `WANT_FF_GPU`: (true/false) Whether to compute the fermion force on GPU
* `WANT_EIG_GPU`: (true/false) Whether to do eigensolves on GPU
* `WANT_GSMEAR_GPU`: (true/false) Whether to do Gaussian smearing on GPU
* `WANT_SHIFT_GPU`: (true/false) Whether to do field shift operations on GPU
* `WANT_SPIN_TASTE_GPU`: (true/false) Whether to do spin-taste operations on GPU
* `WANT_GAUGEFIX_OVR_GPU`: (true/false) Whether to do the gauge fixing on GPU
* `WANT_MIXED_PRECISION_GPU`: (1/2) Whether to drop to single precision where appropriate (=1) or even to half precision (=2). Relevant for mixed precision solves
