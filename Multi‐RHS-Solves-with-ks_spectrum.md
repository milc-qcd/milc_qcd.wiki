# Multiple Right-hand-side Solves

As of early 2025, multiple right-hand-side (MRHS) solves is enabled in QUDA and MILC. MRHS can increase the arithmetic intensity (flops) of your solves resulting in more efficient use of GPU resources and improving total solve time. In practice, we see up to a 2-3x solve time speedup when using MRHS. 

Using MRHS requires some modification of the input parameters file for `ks_spectrum`. Effective use requires some thought and planning in how to group the solves into MRHS sets. There are three obvious groupings with increasing difficulty in implementation:

1. Group the three color solves: An example of this is shown below

2. Group the different source types: Suppose you use three different source types (e.g. `corner_wall_x`, `corner_wall_y`, and `corner_wall_z`), which gives you three different propagators. If you use a single solve set and use `set_type multicolorsource` then your solves will be done with 9 RHS (3 source types $\times$ 3 colors) at a time

3. Group the different source times: Typically when doing spectrum measurements, one computes correlators at multiple timeslices with the different timeslices defined in separate "readin sets". Grouping the different timeslices into MRHS sets would require a different input file organization (they would have to be in the same readin set), but it could be done. One would also need to consider the increased memory needs. Probably this is not worth doing because a sufficiently large MRHS set can be obtained by only grouping the colors and source types

The different grouping approaches can be combined.

## Tuning MRHS

It may be worth testing the different ways of grouping the solves into MRHS as described above. In practice, it seems good to group by source types and colors. Once you see a 2-3x speedup, increasing the number of right-hand sides further will probably not improve the performance much.

It is worth trying different values of the maximum tile size to enable MRHS per thread. By default, this value is 1. Increasing this is probably necessary to achieve a 2-3x speedup. Changing it requires adding a CMAKE flag prior to compiling QUDA. For example:

```bash
-DQUDA_MAX_MULTI_RHS_TILE=3
```

Other values can be tested. Note that this will increase the QUDA build time.

## Examples

MRHS solves are enabled in the `ks_spectrum` input parameters file by choosing either `set_type multisource` or `set_type multicolorsource`. Note that `multicolorsource` is a generalization of `multisource` in that it enables `multisource` *and* it automatically treats the three colors as 3x right-hand sides per solve instead of increasing the number of solves by a factor of 3. Probably it will be easiest to understand this with an example.

We show first the old approach of using `set_type single`. An example solve stanza for a single propagator in the input file might look like:

```
#== KSsolveSet ==
set_type single
inv_type UML
max_cg_iterations 10000
max_cg_restarts 50
check yes
momentum_twist 0 0 0
precision 2
source 0
number_of_propagators 1

#== propagator 0: KSsolveElement ==
mass 0.05252
naik_term_epsilon 0
error_for_propagator 1e-12
rel_error_for_propagator 0
fresh_ksprop
forget_ksprop
```

Then the corresponding part of the output file might look like:

```
solve_ksprop: color = 0
UML inversion with mass 0.052520
dslash_fn_field: fn, notify: Signal QUDA to refresh links
CG: Convergence at 545 iterations, L2 relative residual: iterated = 9.910544e-13, true = 9.910544e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.291150e+00 (fn_QUDA D) masses = 1 iters = 545 mflops = 1.773145e+06
 OK converged final_rsq= 9.8e-25 (cf 1e-24) rel = 1.7e-20 (cf 0) restarts = 0 iters= 545
CG: Convergence at 72 iterations, L2 relative residual: iterated = 9.815284e-13, true = 9.815284e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.966951e-01 (fn_QUDA D) masses = 1 iters = 72 mflops = 1.537671e+06
 OK converged final_rsq= 9.6e-25 (cf 1e-24) rel = 4.2e-23 (cf 0) restarts = 0 iters= 72
solve_ksprop: color = 1
UML inversion with mass 0.052520
CG: Convergence at 546 iterations, L2 relative residual: iterated = 9.594773e-13, true = 9.594773e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.163137e+00 (fn_QUDA D) masses = 1 iters = 546 mflops = 1.971906e+06
 OK converged final_rsq= 9.2e-25 (cf 1e-24) rel = 1.6e-20 (cf 0) restarts = 0 iters= 546
CG: Convergence at 71 iterations, L2 relative residual: iterated = 9.921642e-13, true = 9.921642e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.941729e-01 (fn_QUDA D) masses = 1 iters = 71 mflops = 1.536011e+06
 OK converged final_rsq= 9.8e-25 (cf 1e-24) rel = 4.5e-23 (cf 0) restarts = 0 iters= 71
solve_ksprop: color = 2
UML inversion with mass 0.052520
CG: Convergence at 545 iterations, L2 relative residual: iterated = 9.971822e-13, true = 9.971822e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.161216e+00 (fn_QUDA D) masses = 1 iters = 545 mflops = 1.971550e+06
 OK converged final_rsq= 9.9e-25 (cf 1e-24) rel = 1.6e-20 (cf 0) restarts = 0 iters= 545
CG: Convergence at 72 iterations, L2 relative residual: iterated = 9.852710e-13, true = 9.852710e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.969590e-01 (fn_QUDA D) masses = 1 iters = 72 mflops = 1.535610e+06
 OK converged final_rsq= 9.7e-25 (cf 1e-24) rel = 4e-23 (cf 0) restarts = 0 iters= 72
```

Notice that computing this propagator actually required 6 calls (3 colors $\times$ 2 parities) to the solver.

Now we look at a different example that uses`set_type multicolorsource`:

```
#== set 0: KSsolveSet == Odd sources
set_type multicolorsource
inv_type CGZ
max_cg_iterations 10000
max_cg_restarts 50
check yes
momentum_twist 0 0 0
precision 2
mass 0.03636
naik_term_epsilon 0
number_of_propagators 1

#== propagator 0: KSsolveElement ==
source 0
error_for_propagator 1e-12
rel_error_for_propagator 0
fresh_ksprop
forget_ksprop
```

The output might look something like:

```
solve_ksprop: all colors; mass = 0.036360
Plain CG inversion from zero initial guess for mass 0.036360
CONGRAD5: using QUDA's block solver
ks_congrad_block_parity_gpu: fn, notify: Signal QUDA to refresh links
CG: Convergence at 881 iterations, n = 0, L2 relative residual: iterated = 9.445913e-13, true = 9.445913e-13 (requested = 1.000000e-12)
CG: Convergence at 881 iterations, n = 1, L2 relative residual: iterated = 9.700823e-13, true = 9.700823e-13 (requested = 1.000000e-12)
CG: Convergence at 881 iterations, n = 2, L2 relative residual: iterated = 9.538350e-13, true = 9.538350e-13 (requested = 1.000000e-12)
CONGRAD5: time = 1.095712e+01 (fn_QUDA D) masses = 1 srcs = 3 iters = 881 mflops = 5.397970e+06
 OK converged final_rsq= 9.3e-25 (cf 1e-24) rel = 4.1e-23 (cf 0) restarts = 0 iters= 880
```

In this case, a single call to the solver performs the three color solves simultaneously. In this example, we happen to be using an odd parity source with the CGZ solver, which means the even parity solve is skipped (it is zero), hence, we do not see the doubling of solver calls due to parity as in the previous example.

To group also different source types, one simply adds additional propagator stanzas to the solve set. For example:

```
#== set 0: KSsolveSet == Odd sources
set_type multicolorsource
inv_type CGZ
max_cg_iterations 10000
max_cg_restarts 50
check yes
momentum_twist 0 0 0
precision 2
mass 0.03636
naik_term_epsilon 0
number_of_propagators 3

#== propagator 0: KSsolveElement == corner_wall_x source
source 0
error_for_propagator 1e-12
rel_error_for_propagator 0
fresh_ksprop
forget_ksprop

#== propagator 1: KSsolveElement == corner_wall_y source
source 1
error_for_propagator 1e-12
rel_error_for_propagator 0
fresh_ksprop
forget_ksprop

#== propagator 2: KSsolveElement == corner_wall_z source
source 2
error_for_propagator 1e-12
rel_error_for_propagator 0
fresh_ksprop
forget_ksprop
```

This will solve with 9 RHS (3 colors $\times$ 3 source types) at a time.

## Performance

CG solves with only a single right-hand side are already borderline communication-bound in terms of the halo-exchange in the Dslash. Running CG solves with multiple right-hand sides (MRHS) pushes us well into the communication-bound regime, which limits the performance gain that you should expect with MRHS. For example, on very small systems, we see a ~2x speedup when comparing 3RHS to 1RHS, but this quickly drops to around 1.1x for larger systems.

For best solver performance, one should use mixed precision (double/half), which is enabled by compiling `ks_spectrum` with `WANT_MIXED_PRECISION_GPU=2`. The running should be done with peer-to-peer (P2P) and GPU-direct RDMA (GDR) enabled if possible. You may want to do some empirical tests to determine the best communication partitioning. Given that QUDA is optimized for $x$-fastest (row major) running, it is often better to avoid partitioning the $x$-dimension if possible. We note that empirically, MRHS may be more sensitive to the communication partitioning than 1RHS solves.

#### Benchmarks:

The following benchmarks were performed (Mar. 2026) on Perlmutter using MILC+QUDA. For each case, a total of 12 solves (4 propagators $\times$ 3 colors) are performed with quark mass 0.01555. In all cases, a point source at the origin was used, and `inv_type UML` was used, which results in the ODD parity solves being negligible. The solver used `MAX_MIXED` (i.e. double/half) precision, and the solve criteria was `error_for_propagator 1e-8`.

| Nodes | Lattice Size      | Comms   | 1RHS Solve Time (s) | 1RHS Tflops | 3RHS Solve Time (s) | 3RHS Tflops | MRHS Speedup |
| ----- | ----------------- | ------- | ------------------- | ----------- | ------------------- | ----------- | ------------ |
| 1     | $48^3\times 96$   | 1x1x1x4 | 34.6                | 1.73        | 17.8                | 3.39        | 1.94         |
| 4     | $72^3\times 144$  | 1x2x2x4 | 41.7                | 1.80        | 24.7                | 3.08        | 1.69         |
| 8     | $80^3\times 160$  | 1x2x2x8 | 37.0                | 1.52        | 29.3                | 1.95        | 1.26         |
| 16    | $96^3\times 192$  | 1x4x2x8 | 45.9                | 1.32        | 41.0                | 1.50        | 1.12         |
| 32    | $120^3\times 240$ | 1x4x4x8 | 58.5                | 1.24        | 48.8                | 1.50        | 1.20         |

The solve times are the sum/total over the 12 solves, and the Tflops is the average over the EVEN parity solves. For our largest production lattice:

| Nodes | Lattice Size      | Comms   | 1RHS Solve Time (s) | 1RHS Tflops | 3RHS Solve Time (s) | 3RHS Tflops | MRHS Speedup |
| ----- | ----------------- | ------- | ------------------- | ----------- | ------------------- | ----------- | ------------ |
| 27    | $144^3\times 288$ | 3x3x3x4 | 119                 | 1.48        | 109                 | 1.63        | 1.09         |
| 27    | $144^3\times 288$ | 1x4x3x9 | 108                 | 1.64        | 97.9                | 1.81        | 1.10         |
| 32    | $144^3\times 288$ | 1x4x4x8 | 96.5                | 1.55        | 88.5                | 1.69        | 1.09         |

In terms of node-hours, the 27-node case with `1x4x3x9` comms partitioning performs the best of the three.