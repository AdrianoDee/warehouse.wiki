# Standard Validation

Every new (pre)release includes lots of changes from many developers in many places of `cms-sw`.  You can have an idea of this by checking `TODO: CMSSW/releases/page.com`. Each release cycle usually lasts 3 weeks. So we, as PdmV, have the task to:

1. produce the samples needed to validate those changes, with the RelVal machine;
2. provide the comparisons between the old and the new samples, with the so-called RelMon tool;
3. gather the feedbacks from the groups, with the ValDB database; 

In this section we will see what we produce and how. The rationale under the following setup is to provide the validators with samples with the minimal needed changes in terms of events processed.

## Tickets

**N.B.: This is updated to Sep 2024.**

Currently, for each pre-release, we produce samples for HIN, Phase2 and Run3 (2024) conditions. In all the cases we produce also samples with pile-up. So, then the very first step is to produce enough MinBias samples to simulate the PU.

### Min Bias GEN-SIM for PU

In order to do this the best way would be to create three tickets each one with a single MinBias wf corresponding to 

1. Run3 MinBias GEN-SIM only;
2. Phase2 MinBias GEN-SIM only;
3. HIon MinBias GEN-SIM only.

|             | **HIon 2023** | **2024** | **Phase2 D110** |
|-------------|---------:|---------:|-----------------:|
| **MinBias Wf Numbering** | 161.03    | 12840    |           29640 |
	
create the RelVals and then delete the steps after the GEN-SIM step. In order to do this check the section on how to modify the single RelVal wf.

**N.B.: This procedure will be easier once we will have GEN-SIM only wfs.**


### No PU Samples

The noPU samples for Phase2, HIN and Run3 (2024) may go in parallel with the MinBias ones (given they don't depend one on another). In a normal situation, in order to minimize the statistical fluctuations we can recycle the GEN-SIM from the Reference release (check the Recycle Input section). Then we will need two pairs of set of samples per each contition (so 2x3):

1. a set of three *Recycled* GEN-SIM tickets which takes as input the GEN-SIM from the previous cycle;
2. a set of three *Regenerated* GEN-SIM tickets to be used a reference in the next cycle.

In this way we always have fresh GEN-SIM to use in the next iteration and don't rely always on the same set.

Note that, if in a specific release there have been changes to the SIM step that we want to probe  we will rely only on the Regenerated GEN-SIM that then will act as target for the current cycle and as reference for the next one. 

**N.B.: This procedure could be updated to use a common set of GEN rerunning the SIM step everytime.**


### PU Samples

Once the MinBias GEN-SIM have been produced (should take no more than a couple of days) we can proceed to produce the PU samples for (again) Phase2, HIN and Run3. In order to use the freshly produced MinBias, one would need to write the corresponding MinBias GT String under the "Overwrite GT String" field in the ticket creation. The schema below shows a simplified representation of the validation process for standard noPU and PU samples.


<img width="1000" alt="image" align="center" src="https://github.com/user-attachments/files/16729316/relval_schema.pdf">

---

#### RecoOnly PU Samples

For Run3 and Phase2 conditions, and for a reduced set of signature workflows (TTbar, ZEE, ZMM, ZTT, QCD) we will run also the so-called RecoOnly wfs, for which we recycle the previous release GEN-SIM-DIGI-RAW and run all ste stesp starting direclty from RECO. This is a way to provide the validators with PU samples with exactly the same underlying events.

For HIN PU, since we run just few workflows, we run all of them also in a RecoOnly. 

**N.B.: Recycling only the GEN-SIM would be useless due to the randomized PU mixing step happening at DIGI level.**

In order for these wfs to run properly one need to check to things for each RelVal wf:

1. the conditions should be aligned to the one used to produce the DIGI-RAW in the previous release. An easy way to do is to check the GT string of the input release and modify the GT for the RecoOnly wfs accordingly. E.g. if the sample in input is `/RelValTTbar_14TeV/CMSSW_14_0_9-PU_140X_mcRun3_2024_realistic_v14_RV245_2024-v1/GEN-SIM-DIGI-RAW` then the `conditions` filed of each RelVal should read `140X_mcRun3_2024_realistic_v14`. 

2. move to empty the `pileup` and `pileup_input` fields given these are not really needed at RECO step. This is not really mandatory but for sure will allow the production to go faster (not having to access any useless MinBias dataset).

The schema below shows a simplified representation of the PU RecoOnly tickets.

<img width="1000" alt="image" align="center" src="https://github.com/user-attachments/files/16729343/relval_RecoOnly.pdf">


#### reHLT PU Samples

As for the RecoOnly, but only for Run3, we produce a reduced set of workflows (TTbar, ZEE, ZMM, ZTT, QCD) for which the HLT is re-run on top of the GEN-SIM-DIGI-RAW. A set of special wfs numbers is needed since, by default the HLT step is run together with the DIGI (and so the PU mixing). The ticket should then be created with `Recycle input of` field set to `HLT`. In this way we recycle the RAW with the PU already included, and on top of that we run the HLT and all the subsequent step.

At the moment, once the wfs are created, a furter step is needed for them to run properly:
1. the `process` field for the HLT step should be renamed to be `reHLT`;
2. the `hltProcess` fileds for the following steps should be `reHLT` too (so that all the subsequent DQM and validation steps read the correct collections).


### Run3 BPH Samples

For B-physics we run a set of special wfs, identified by the `*.81` suffix, on top of few special fragments. Due to the very low GEN filtering efficiency, that is disruptive for our computing resources, the GEN-SIM recycling schema used for standard Run3 samples is not viable.

In this case we do something slighlty different. Each closed release (so e.g. `12_5_0`,`13_0_0`, or `14_1_0`) we produce the common GEN once for all the following cycle (so `12_6_0_preX`, `13_1_0_preX`, `14_2_X`). Then we the noPU and PU BPH workflows recycling the common GEN. 

It's worth anyway, to check with GEN group if they think something imporant changed in the latest pre-release so that we need to re-run the wfs from the GEN step (and then use those as the baseline for the future). Check also that there was no major change in the beam spot for the conditions we run (now the standard automatic ones 2024).
 
**N.B.: For 14_1_X cycle we have produced these for the first time in 14_1_0_pre6 since before the GENOnly wfs were not defined. **

The schema below shows a simplified representation of the BPH tickets. **Thought for the future: this schema may be applied to all MC tickets.**

<img width="1000" alt="image" align="center" src="https://github.com/user-attachments/files/16729516/relval_schema_bph.pdf">


### Data Tickets

Together with the MC tickets we run a set of data RelVals in which we recycle the RAW for different PDs and Eras. We have a set of three tickets, one per each year (2022, 2023 and 2024). These usually takes some time and may be sent together with the MinBias wfs (since they don't depend on them). 


## Wfs Ids

Find in the table [here](https://docs.google.com/spreadsheets/d/1ScXr8c2iAHr8SpHlkQw0-EB5w6U-5bYtEwUDdjNwhG0/pubhtml?gid=0&single=true&widget=true&headers=false) all the wfs numbers updated for the latest release (updated to `14_1_0_pre6`).

## Tickets Summary Schema

Find in the table [here](https://docs.google.com/spreadsheets/d/1ScXr8c2iAHr8SpHlkQw0-EB5w6U-5bYtEwUDdjNwhG0/pubhtml?gid=0&single=true&widget=true&headers=false) all the wfs numbers updated for the latest release. In addition find [here](https://cms-pdmv-prod.web.cern.ch/relval/tickets?cmssw_release=*CMSSW_1_2_3*&shown=171&page=0&limit=50&sort=memory&sort_asc=false) some "dummy" tickets in a non-existing `CMSSW_1_2_3_preX` or `CMSSW_1_2_3`. You can clone this **but CHECK THEM**.

## An useful (growing) checklist

- [ ] You may want to check CMS-RECO-PROFILING page for the measured memory usage for the release to validate. In the past we have experienced jumps between releases that caused many wfs to fails. If you have any doubts check with RECO conveners.
- 