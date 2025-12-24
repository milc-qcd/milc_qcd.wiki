# Gauge Flow

In MILC, gauge flow is performed using the `wilson_flow` application. 

Specific build targets include:

* `wilson_flow`: Gauge flow using a 3rd-order Runga-Kutta integrator

* `wilson_flow_bbb`: Gauge flow using a 4th-order Runga-Kutta integrator. This is the most common application to use for gauge flow

Build targets that end in "\_a" support anisotropic flow.

### Flow Type

Wilson, Symanzik, Zeuthen

### Integrators

### Observables

Clover term, plaquette, rectangle, topological charge

## Gauge Flow on CPU

## Gauge Flow on GPU (QUDA)

There is a factor of 3 difference between MILC and QUDA's plaquette and rectangle values.