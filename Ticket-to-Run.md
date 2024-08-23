# Standard Validation

Every new (pre)release includes lots of changes from many developers in many places of `cms-sw`.  You can have an idea of this by checking `TODO: CMSSW/releases/page.com`. Each release cycle usually lasts 3 weeks. So we, as PdmV, have the task to:

1. produce the samples needed to validate those changes, with the RelVal machine;
2. provide the comparisons between the old and the new samples, with the so-called RelMon tool;
3. gather the feedbacks from the groups, with the ValDB database; 

In this section we will see what we produce and how.

## Basic Tickets

**N.B.: This is updated to Sep 2024.**

Currently, for each pre-release, we have a set of 12 *base* tickets:

1. standard Run3 2024 wfs with and without PU (PU=`Run3_Flat55To75_PoissonOOTPU`) [2 tickets];
3. special b-physics wfs (`*.81`) with and without PU [2 tickets];
5. standard Phase2 2026 wfs with and without PU (PU=`AVE_200_BX25`)[2 tickets];
7. HIon wfs with 2023 conditions with and without PU [2 tickets];
9. data ReHLT+ReReco wfs for 2022, 2023 and 2024 samples [3 tickets].

Together with these it's also good to produce some higher statistics MinBias (only the GEN-SIM) to be used as PU input. This is not stricly needed because the PU RelVals will pick automatically the default MinBias sample **(LINK TO THE GTSTRING)**. But keeping the MinBias and the wfs aligned is, in general, more correct and safer (e.g. if conditions changed). So we will need three tickets with a singled MinBias wf:

10. Run3 MinBias GEN-SIM only;
11. Phase2 MinBias GEN-SIM only;
12. HIon MinBias GEN-SIM only.

Let's see th

![schema_relvals_standard](https://github.com/user-attachments/assets/8f1fd430-d436-43cd-a8a2-0c8e75a03474)


## Wf IDs to be run


## An useful checklist

- [ ] You may want to check CMS-RECO-PROFILING page for the measured memory usage for the release to validate. In the past we have experienced jumps between releases that caused many wfs to fails. If you have any doubts check with RECO conveners.
- 