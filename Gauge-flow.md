# Gauge Flow

In MILC, gauge flow is performed using the `wilson_flow` application. 

Build targets that end in "\_a" support anisotropic flow.

### Flow Type

Wilson, Symanzik, Zeuthen

### Integrators

In MILC, there are a number of flow integrators available including low-storage Runge-Kutta schemes, Runge-Kutta-Munthe-Kaas schemes, and adaptive schemes. The different integrators are selected by compiling different make targets. The most commonly used ones are:

* **wilson_flow:** Low storage third-order 3-stage Runge-Kutta integrator
* **wilson_flow_bbb:** Low storage fourth-order 6-stage Runge-Kutta integrator

The latter, `wilson_flow_bbb`, is the usual production target.

### Observables

Clover term, plaquette, rectangle, topological charge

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
To run symanzik flow, simply substitute wilson<->symanzik.

## Gauge Flow on GPU (QUDA)

There is a factor of 3 difference between MILC and QUDA's plaquette and rectangle values.