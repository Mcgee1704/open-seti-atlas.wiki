# Green Bank · S band and short drift tracks in blc26 · 14 December 2026

We reanalysed the Green Bank observations of 3I/ATLAS from 18 December 2025. All **270 S-band measurements** for the original 45 candidates are now available. In each of the four channels below, the search for the corresponding L-band track stayed below threshold.

| Channel | Additional target scans | Additional reference scans |
|---|---|---|
| ch27679 | 0031 | 0034 |
| ch28162 | 0031 | 0034 |
| ch30783 | 0029, 0031, 0033 | 0030, 0034 |
| ch31234 | 0029, 0031, 0033 | 0030, 0034 |

[Measurements for all four channels](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/s-check.csv) · [Previous coverage](https://github.com/Mcgee1704/open-seti-atlas/wiki/Short-drift-search-2026-12-13)

## First 512 C-band windows

Of 1,536 measurements in each group, 139 target scores and 121 reference scores exceeded the search threshold. The strongest target track, at **7,261.174830 MHz** with a drift of +1.00 Hz/s over 73 seconds, did not recur in the other target scans. Across 41 pairs of Allen Telescope Array (ATA) measurements from July 2025, the received frequency ranked 52nd out of 81. This feature has low follow-up priority. The measurements do not establish an extraterrestrial origin.

[Report and figures in German](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/README.md) · [139 features above threshold](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/leads.csv) · [ATA measurement pairs](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/ata-scans.csv)

## Two target scans at 7,255.237403 MHz

One pair stood out in the expanded comparison of **4,384 windows**. When fitted separately, scans 0047 and 0049 both exceeded the threshold of 5.359. When we applied the duration and drift rate from each scan to the other, both scores fell below threshold. The frequency resolution was 2.794 Hz. The cause remains unknown.

| Scan | Duration | Drift rate | Search score |
|---|---:|---:|---:|
| 0047 | 36.51 s | −0.75 Hz/s | 5.437 |
| 0049 | 48.68 s | −0.70 Hz/s | 5.442 |

We defined the pairing rule **after inspecting the data**. Of 458 pairs of above-threshold events in the same window, one met the rule. In 593 of 20,000 control runs with shifted window positions, at least one target pair also met it. These counts cannot establish the probability of an extraterrestrial origin.

[All pairs](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/pairs.csv) · [Control runs](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/rotations.json) · [Spectra and time series](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair.png)

For a source moving with 3I/ATLAS and transmitting at a constant frequency, we would expect a shift of about −671 Hz over the 742 seconds between events. The observed centres fell in the same channel. At the ATA, the frequency ranked 3rd out of 81 at a fixed drift rate. Removing the strongest measurement pair reduced its rank to 48th. Allowing the drift rate to vary at every comparison frequency gave a rank of 38th. The pair lacks independent confirmation.

[Prediction using JPL data](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair-doppler.json) · [Individual ATA measurements](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/ata-scans.csv) · [Robustness check](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/robustness.json) · [Drift comparison](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/all-slopes.json)

## Follow-up priorities and filter test

The first priority is to check the pair on a different observing date with a simultaneous reference measurement and a check for local radio interference. The isolated track at 7,184.875657 MHz and the possible background line at 7,313.695703 MHz have lower priority.

[Machine-readable assessment](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/interpretation.json) · [Search coverage](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/inventory.json)

At the higher signal strength tested in a separate frequency range, the additional short-duration filter recovered **302 of 320** injected six-second signals. The previous filter recovered 152. In 640 unmodified reference windows, the number of above-threshold scores rose from 36 to 38.

[Control measurements](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/short-summary.json) · [Figure](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/validation.png) · [Full report and sources in German](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/README.md) · [Methods and reproduction](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/METHODS.md)

## Final coverage for the day

Three more blocks added 96 windows to the pair comparison, bringing the total to **4,480 windows**. Of 13,440 measurements per group, 1,121 target scores and 1,091 reference scores exceeded threshold. No track exceeded threshold again at the same duration and drift rate in the target follow-ups with available coverage. For 54 events, at least one prediction based on continued drift fell outside the stored frequency range. The next search starts at block 12 of the third section.

[Additional measurements](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/third/remainder/events.csv) · [Recurrence tests](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/third/remainder/recurrence.csv) · [Full inventory](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/inventory.json) · [Cross-telescope results in German](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/README.md)
