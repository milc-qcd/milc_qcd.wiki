# Gauge Flow

In MILC, gradient flow of the gauge field is performed using the `wilson_flow` application. 

See [arXiv:1006.4518v3](https://arxiv.org/abs/1006.4518)

### Flow Type

Both Wilson and Symanzik flow are supported.

Build targets that end in "\_a" support anisotropic flow.

### Integrators

In MILC, there are a number of flow integrators available including low-storage Runge-Kutta schemes, Runge-Kutta-Munthe-Kaas schemes, and adaptive schemes. The different integrators are selected by compiling different make targets. The most commonly used ones are:

* `wilson_flow`: Low storage third-order 3-stage Runge-Kutta integrator
* `wilson_flow_bbb`: Low storage fourth-order 6-stage Runge-Kutta integrator

The latter, `wilson_flow_bbb`, is the usual production target.

### Observables

After each flow step, the following observables are computed and printed:

* clover energy: The field strength tensor $F_{\mu\nu}(x)$, aka the clover energy, at the lattice site site $x$ involves the four plaquettes in the $\mu\nu$ plane that touch the site $x$. The spatial and temporal components of the clover energy are printed separately.
* plaquette: The spatial and temporal components are printed separately.
* rectangle: Like the plaquette but 1x2 and 2x1 rectangles instead of 1x1. The spatial and temporal components are printed separately.
* topological charge: The topological charge is computed by taking traces of elements of $F_{\mu\nu}(x)$

## Gauge Flow on CPU

To run MILC's gauge flow on CPU, one would typically start by compiling QIO and QMP and then compiling the `wilson_flow_bbb` target using a command like:
```
MY_CC=cc \
MY_CXX=CC \
ARCH="" \
COMPILER="gnu" \
OPT="-O3 -Ofast -g" \
LDFLAGS="-g " \
PRECISION=2 \
MPP=true \
OMP=true \
WANTQIO=true \
WANTQMP=true \
QIOPAR=[Path to QIO installation] \
QMPPAR=[Path to QMP installation] \
make -j 1 wilson_flow_bbb
```
Then, e.g., to run wilson flow on a $64^3 \times 96$ gauge configuration, one would use an input file like:
```
prompt 0
nx 64
ny 64
nz 64
nt 96

reload_parallel [Path to gauge configuration]
wilson
exp_order 8
stepsize 0.05
stoptime 6.0
forget
```
To run symanzik flow, simply replace "wilson" with "symanzik" in the input file.

## Gauge Flow on GPU (QUDA)

Support for offloading gauge flow to QUDA is preliminary and requires the `quda_gauge_flow` branch of `milc_qcd`.

_Note, MILC and QUDA use different normalization conventions for the plaquette and rectangle observables. One should multiply the QUDA observables by 3.0 to recover the MILC observables._

After compiling QUDA, build the MILC application using a command like:
```
CUDA_PATH_TMP=`which nvcc`
CUDA_HOME=${CUDA_PATH_TMP/\/bin\/nvcc/}

MY_CC=cc \
MY_CXX=CC \
ARCH="" \
GPU_ARCH="nvidia" \
OFFLOAD="CUDA" \
COMPILER="gnu" \
OPT="-O3 -Ofast -g" \
LDFLAGS="-g " \
CUDA_HOME=${CUDA_HOME} \
QUDA_HOME=[Path to QUDA installation] \
WANTQUDA=true \
PRECISION=2 \
MPP=true \
OMP=true \
WANTQIO=true \
WANTQMP=true \
QIOPAR=[Path to QIO installation] \
QMPPAR=[Path to QMP installation] \
make -j 1 wilson_flow_bbb
```
The same input file can be used as that for CPU flow.

### Performance of QUDA Gauge Flow

**0.09 fm ( $64^3 \times 96$ lattice size ):**

On a CPU node using 128 cores, 40 steps of Wilson flow took 1234s and 40 steps of Symanzik flow took 3993s during a single benchmarking run. On one GH200 GPU (1 GPU not 1 node!) the same took 15.6s and 45.9s respectively. This means (in some sense) that 1 GH200 ∼ 10125 CPU cores for Wilson flow and 1 GH200 ∼ 11135 CPU cores for Symanzik flow. This is an ideal case for the GPU running because the 0.09 fm lattice fits on a single GH200 (no inter-GPU or inter-node communication is needed) and almost completely fills the GPU.

**0.04 fm ( $144^3 \times 288$ lattice size ):**

This is now a much larger lattice, so even the GPU case cannot escape the need for inter-node communication. GPU flow benchmarks on Perlmutter are compared to Perlmutter CPU production runs done in 2022. In 2022, 720 steps of Wilson flow performed on 64 CPU nodes took 2.97 hours, whereas today (2025) the same performed on 32 GPU nodes takes 10.6 minutes. In this comparison, 1 A100 ∼ 1080 CPU cores. For Symanzik flow, the CPU running was done on 128 nodes and 720 flow steps took 4.69 hours for one particular config, but only takes 15.2 minutes when run on 32 GPU nodes. In this comparison, 1 A100 ∼ 2360 CPU cores.