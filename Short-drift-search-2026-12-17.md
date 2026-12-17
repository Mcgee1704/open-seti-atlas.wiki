# Short drift search · 17 December 2026

**No independently confirmed signal.** Green Bank scan 0049 contains a 36.51 s track at 7301.823746 MHz drifting at −0.45 Hz/s. Neither of the other target visits reproduces it. The [ATA study, Table 4](https://arxiv.org/pdf/2512.18142) excluded 7300–7307 MHz because of interference. Its mask warrants caution but cannot identify the cause at Green Bank.

[Report and figures](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/README.md) · [Measurements](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/events.csv) · [Interpretation in JSON](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/interpretation.json) · [Workflow and reproduction](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/METHODS.md) · [Checksums](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/SHA256SUMS)

## Coverage and controls

We searched 26 of 64 blocks of the fifth blc26 strip, adding 832 windows with three target visits and three references each. There were 219 target and 203 reference crossings in 2,496 measurements per role. The difference of 0.64 percentage points has a 95% block bootstrap interval of −1.52 to +2.96 points. The combined 9,024 windows yielded no new matching pair. [Coverage and next blocks](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/inventory.json) · [Repeat tests](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/recurrence.csv)

For the previous 7164.236009 MHz event, 35 additional simultaneous ATA beam pairs placed the strongest contrast 23rd among 81 positions. Swapping the beam roles in groups produced an equally large or larger count difference somewhere in the grid in 124 of 128 assignments. This comparison does not confirm a repeat. [Paired measurements](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/holdout/ata-scans.csv) · [Assignment test](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/beam-check.json)

## Follow-up priorities

1. Obtain a new epoch for the two 7255.237403 MHz events. Both prior detections came from a single observing date.
2. Check 7266.649247 MHz at another site. Its 97.35 s fit survives removal of the strongest integration, but an offset scan also has a different peak in this window.
3. Test 7249.103055 MHz alongside it. Both halves favour +0.45 Hz/s, but the same window contains a reference crossing at a different slope. [Split fits](https://github.com/Mcgee1704/open-seti-atlas/blob/f1c29eff11abd3e47022f7b9a29b9893d2aa53e1/science/discovery/followups/2026-12-17/secondary-stability.json)
4. Keep 7301.823746 MHz for interference checks with simultaneous reference beams and a changed receiver tuning.

Resume at block 26. The [discovery register](https://github.com/Mcgee1704/open-seti-atlas/tree/main/science/discovery) retains earlier results including the [14 completed S-band checks](https://github.com/Mcgee1704/open-seti-atlas/tree/main/science/discovery/followups/2026-12-14).

## Additional checks

Two of 27 weak-repeat marks show elevated fixed-channel scores in all three reference scans. All marks are retained. The separate voltage channel has 40 of 80 pieces verified and remains untested. The [sky atlas](https://mcgee1704.github.io/open-seti-atlas/) now covers 54,144 Green Bank measurements. Separate signal shapes recovered 54 of 96 inserted signals versus 37 for the straight filter, with 28 versus 20 control marks. The primary method remains unchanged.
