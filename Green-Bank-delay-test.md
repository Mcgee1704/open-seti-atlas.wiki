# Testing repeated modulation in Green Bank voltages

26 December 2026 · [Full method and diagram](https://github.com/Mcgee1704/open-seti-atlas/tree/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay) · [Machine-readable interpretation](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/interpretation.json)

**No excess was observed in the first pointing group.** Three of 240 frames exceeded the filtered threshold in each group. None of these counts establishes an extraterrestrial source.

## What was measured?

Two simultaneous feeds can exchange relative power without a large change in total power. We searched for a repeat or inversion of either pattern at every delay from 1 to 4,096 samples. A 16-tap filter trained on a second pointing reduced predictable structure. Raw measurements were retained for comparison.

The [Green Bank archive](https://bldata.berkeley.edu/ATLAS/GB_ATLAS_raw/) supplied blc23 scans 13–16, block 1, adjacent channels 1 and 2. The paired pointings are sequential. Their roles are provisional. The experiment is separate from the blc26 drift search.

| Pair | Frames | First / control before filtering | First / control after filtering | Strong test patterns recovered |
| --- | ---: | ---: | ---: | ---: |
| 13 and 14 | 120 | 1 / 3 | 2 / 2 | 120 |
| 15 and 16 | 120 | 0 / 1 | 1 / 1 | 120 |

## What passed?

- [Numerical audit](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/confirmed.json) covered 262,144 score comparisons. Direct sums and a packed FFT on a second computer agreed with FFTW within 5.64e-14.
- [Independent processing of the same recording](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/replay.json) reproduced all 240 tested peak positions and magnitudes within 1e-8. This checks execution, not a second observation.
- [Acceptance criteria](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/PROTOCOL.md) were met for background measurement. The control crossing fraction was 1.25%. Its approximate 95% Wilson interval of 0.43–3.61% assumes independent frames and extends above the 2% gate.

## What remains open?

The [worker](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/survey.py) runs periodically under resource limits. It does not promote candidates. A second epoch and independent control pointings are needed because the same control trains the filter. Receiver artifacts, weak signals and mild reference mismatches remain unresolved. The synthetic timing ratio does not describe the speed of this survey.

[Aggregate results](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/out.json) · [Input checksums](https://github.com/Mcgee1704/open-seti-atlas/blob/e00eb49b3963b9e5e0e7b23b7e24ea1f531e6238/science/accelerate/delay/pins.json) · [Prior ATA autocorrelation work](https://arxiv.org/abs/1506.00055)
