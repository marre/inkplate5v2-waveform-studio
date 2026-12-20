# Pinned reference data

The files under `bsp/src/` are verbatim snapshots of these two source files
at BSP revision [e6f958651aafd618b0cdadfaadbce3f4f41cba1f](https://github.com/marre/inkplate5v2-rs/tree/e6f958651aafd618b0cdadfaadbce3f4f41cba1f).
They are input fixtures only, not compiled or linked in Studio.

| File | Source | License |
| --- | --- | --- |
| bsp/src/waveform/inkplate5v2.rs | [BSP waveform](https://github.com/marre/inkplate5v2-rs/blob/e6f958651aafd618b0cdadfaadbce3f4f41cba1f/src/waveform/inkplate5v2.rs), originally Soldered MicroPython `7496fca35f6ccce1acccb6efdf4bce5a15e42df9`, `wave_3b_inkplate5v2` | MIT, see ../LICENSES/Inkplate-micropython-MIT.txt |
| bsp/src/refresh_plan.rs | [BSP plan](https://github.com/marre/inkplate5v2-rs/blob/e6f958651aafd618b0cdadfaadbce3f4f41cba1f/src/refresh_plan.rs) | Apache-2.0 |
| ../analyzer/fastepd.json | [FastEPD.inl](https://github.com/bitbank2/FastEPD/blob/4eb83bb90c9a8a04c6fd2b73f64cfe76aba1547f/src/FastEPD.inl), transcribed numeric values, no changes to values | Apache-2.0, see ../LICENSES/FastEPD-Apache-2.0.txt |

Timing evidence: [BSP performance report](https://github.com/marre/inkplate5v2-rs/blob/e6f958651aafd618b0cdadfaadbce3f4f41cba1f/docs/performance.md),
measured at a7e70e3; the analyzer models row-write timestamps from aggregate
timing, not measured physical pixel hold. See the [analyzer README](../analyzer/README.md).
Advance snapshots deliberately, record the new source revision and update
independent regression tests. No fetching code or data at runtime.
