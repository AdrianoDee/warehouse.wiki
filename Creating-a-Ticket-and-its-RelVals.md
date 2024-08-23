In this guide you will understand how to create a new ticket, create the RelVals for that ticket and modify them. As a first step go to the [RelVal Tickets page](https://cms-pdmv-prod.web.cern.ch/relval/tickets)

#RelVal Tickets


Tickets are the way to easily create a set of RelVals (i.e. workflows) with a specific release and the same metadata such as number of cores,  the scram architecture, the memory allocated. Ticket itself is a one-use-only object - when ticket is created, it can be then used to create RelVals and after that it is there only for the bookkeeping purposes or to abort the already submitted workflows. 

A ticket can be seen as the runTheMatrix.py command - a single instance creates and submits multiple RelVals with identical metadata. Most of ticket attributes directly represent runTheMatrix.py arguments.


## Create a Ticket

<img width="700" alt="image" align="center" src="https://github.com/user-attachments/assets/c1efeed3-f5ea-4f22-b658-f0a25a2702d3">

On the RelVal machine page, click on the "Tickets" tab in the top bar. From here, to create a ticket you have two ways (circled in red above):

1. create a ticket from scratch by clicking "New Ticket" in the bottom left;
2. clone an existing one by using the "Clone" button. This will keep all the parameters of the cloned ticket.


<img width="400" alt="ticket" align="right" src="https://github.com/user-attachments/assets/a0e31981-b21a-4b1b-9830-a442bf996cfc">


Either way you will see a form like the one right here. All the entries are listed and explained in the table at the bottom of the page. Let's see in detail few of them.

***N.B.**: Once the ticket RelVals have been created, if a RelVal needs to be created, one will need to create new ticket from scratch.*

### Workflow IDs to cmsDriver arguments

Workflow IDs are converted to the final `cmsDriver.py` commands using the workflow matrices defined in in CMSSW. There are a multiple matrices available, e.g. `standard`, `upgrade`, `generator`, etc. Based on chosen matrix in a ticket, appropriate file will be used to fetch workflow steps from workflow IDs. All the matices [are available here](https://github.com/cms-sw/cmssw/tree/master/Configuration/PyReleaseValidation/python) with the naming schema `relval_TYPEOFMATRIX.py`. 

***N.B.**: The matrices evolve with cms-sw so not all the wokflows IDs will be availabe in any release.*

If you want to have an idea of all the workflows included in a specific matrix you can check it by yourself by using the `runTheMatrix.py -n -w MATRIXNAME` once you have set up your `cms-sw` area. As an example:

```bash
cmsrel CMSSW_14_0_0
cd CMSSW_14_0_0
cmsenv
runTheMatrix.py -w upgrade -n

```

will dump all the (many) `upgrade` matrix workflows.

```bash
ignoring non-requested file relval_standard
ignoring non-requested file relval_highstats
ignoring non-requested file relval_pileup
ignoring non-requested file relval_generator
ignoring non-requested file relval_extendedgen
ignoring non-requested file relval_production
ignoring non-requested file relval_ged
processing relval_upgrade
ignoring non-requested file relval_cleanedupgrade
ignoring non-requested file relval_gpu
ignoring non-requested file relval_2017
ignoring non-requested file relval_2026
ignoring non-requested file relval_identity
ignoring non-requested file relval_machine
ignoring non-requested file relval_premix
ignoring non-requested file relval_nano

found a total of  108050  workflows:
10000.0 FourMuPt_1_200_pythia8_2017_GenSim+Digi_2017+RecoFakeHLT_2017+HARVESTFakeHLT_2017+ALCA_2017+Nano_2017 
10001.0 SingleElectronPt10_pythia8_2017_GenSim+Digi_2017+RecoFakeHLT_2017+HARVESTFakeHLT_2017+ALCA_2017+Nano_2017 
10002.0 SingleElectronPt35_pythia8_2017_GenSim+Digi_2017+RecoFakeHLT_2017+HARVESTFakeHLT_2017+ALCA_2017+Nano_2017 
10003.0 SingleElectronPt1000_pythia8_2017_GenSim+Digi_2017+RecoFakeHLT_2017+HARVESTFakeHLT_2017+ALCA_2017+Nano_2017 

[...]

29550.101 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot+DigiTriggerPU_Aging1000_2026D109PU+RecoGlobalPU_Aging1000_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.103 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot+DigiTriggerPUAging3000_2026D109PU+RecoGlobalPUAging3000_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.141 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot+DigiTriggerPU_ITSignalShape_2026D109PU+RecoGlobalPU_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.631 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_ecalComponent+DigiTriggerPU_ecalComponent_2026D109PU+RecoGlobalPU_ecalComponent_2026D109PU 
29550.632 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_ecalComponentFSW+DigiTriggerPU_ecalComponentFSW_2026D109PU+RecoGlobalPU_ecalComponentFSW_2026D109PU 
29550.633 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_ecalTPPh2+DigiTriggerPU_ecalTPPh2_2026D109PU+RecoGlobalPU_ecalTPPh2_2026D109PU 
29550.634 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_ecalTPPh2Component+DigiTriggerPU_ecalTPPh2Component_2026D109PU+RecoGlobalPU_ecalTPPh2Component_2026D109PU 
29550.635 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_ecalTPPh2ComponentFSW+DigiTriggerPU_ecalTPPh2ComponentFSW_2026D109PU+RecoGlobalPU_ecalTPPh2ComponentFSW_2026D109PU 
29550.78 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot+DigiTriggerPU_L1Complete_2026D109PU+RecoGlobalPU_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.911 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_DD4hep+DigiTriggerPU_2026D109PU+RecoGlobalPU_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.98 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot+DigiTriggerPU_PMXS2_2026D109PU+RecoGlobalPU_PMXS2_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.99 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_PMXS1S2+PREMIX_2026D109PU_PremixHLBeamSpotPU_PMXS1S2+DigiTriggerPU_PMXS1S2_2026D109PU+RecoGlobalPU_PMXS1S2_2026D109PU+HARVESTGlobalPU_2026D109PU 
29550.999 Hydjet_Quenched_MinBias_5362GeV_2026D109PU_GenSimHLBeamSpot_PMXS1S2PR+PREMIX_2026D109PU_PremixHLBeamSpotPU_PMXS1S2PR+DigiTriggerPU_PMXS1S2PR_2026D109PU+RecoGlobalPU_PMXS1S2PR_2026D109PU+HARVESTGlobalPU_PMXS1S2PR_2026D109PU 

30 workflows with 1 steps
37316 workflows with 3 steps
36723 workflows with 4 steps
33622 workflows with 5 steps
359 workflows with 6 steps
```


Once workflow's list of step names is fetched from the matrix file, [this file](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/relval_steps.py) is used to convert step names to actual cmsDriver arguments. These arguments are then downloaded to RelVal machine and used to generate RelVal workflows. This happens in the background and is not visible to the user. But using `runTheMatrix.py -w MATRIX -l WFNUMBER --dryRun` you can also check locally the standard (i.e. without any extra modification you may apply) set of `cmsDriver.py` commands defined by the wf. Remove `--dryRun` if you want to actually run the set of commands to test them.

***N.B.**: The RelVal machine **does not** really use runTheMatrix.py itself but the workflows are defined in the same way. RelVal machine uses alternative script - [run_the_matrix_pdmv.py](https://github.com/cms-PdmV/RelVal/blob/master/core/utils/run_the_matrix_pdmv.py) - to dump the cmsDriver arguments from CMSSW.*

#### The `upgrade` matrix is special

The `upgrade` matrix is a bit special since, while the name spells "upgrade", it actually includes workflows for Run3, Phase2, HIon conditions. The core of this matrix is in [`/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py`](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py) rater than in `relval_upgrade.py` (that basically is only a wrapper). Basically it builds a list of workflows from the combination of three lists:
- a set of conditions defined in [`upgradeKeys[2017]`](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py#L12) for Phase1 and [`upgradeKeys[2026]`](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py#L12) for Phase2. These include different GTs, HLTs, geometries and PU depending on the key. See, as an example example, the ["2023" conditions](https://github.com/cms-sw/cmssw/blob/7ec6c9090076540f97ac8c2c709938abb1becd60/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py#L2881-L2888);

```
'2023' : {
        'Geom' : 'DB:Extended',
        'GT' : 'auto:phase1_2023_realistic',
        'HLTmenu': '@relval2023',
        'Era' : 'Run3_2023',
        'BeamSpot': 'DBrealistic',
        'ScenToRun' : ['GenSim','Digi','RecoNanoFakeHLT','HARVESTNanoFakeHLT','ALCA'],
    },
```

- a set of GEN fragments defined in the [`upgradeFragments`](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py#L3217) dictionary. For example, `('FourMuPt_1_200_pythia8_cfi', UpgradeFragment(Kby(10,100),'FourMuPt1_200'))` reads as:
  - `FourMuPt_1_200_pythia8_cfi` fragment to be used;
  - `UpgradeFragment(Kby(10,100)` states the number of GEN events (pre gen-filtering) as the total number of events (10K) x number of jobs (100) (== 100 events per job);
  - `FourMuPt1_200` short name for the workflow;

- a set of python classes `class UpgradeWorkflow_*(UpgradeWorkflow):` defining some special modifications to be applied for each workflow. Each of this classes is identified by a decimal offset that is added to the wf number. For example, the [BPH workflows](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/upgradeWorkflowComponents.py#L2237), that include some special plots in the DQM, are identified by the `*.81` offset. This mean that if the the "baseline" workflow number is XXXX the BPH one will be XXXX.81.

***N.B.**: The offsets are not defined for all the fragments. Each class has its own set of conditions to filter the fragments. E.g. the BPH workflows have the following condidtion selecting only B mesons, the Psi(2S) and Xi fragments:*
```
[...]
self.__frags = ["B0","Psi2S","Bu","Bd","Xi","Bs"]
[...]
def condition(self, fragment, stepList, key, hasHarvest):
	return any(frag in fragment for frag in self.__frags)
```


### Recycling the Inputs 

#### Recycle GS

If `Recycle GS` option is selected, RelVal `run_the_matrix_pdmv.py` will add the `INPUT` suffix to first step name of each workflow and will try to fetch the step with INPUT in the name. The input search will use the GTString and the fragment name to search on DAS for the input.

[TODO: an example? The Recycle input of should be clear enough.]

#### Recycle input of ...

`Recycle input of` field allows to generalize the `Recycle GS` logic to any step in the chain, allowing to specify a the RelVal step which should have its input recycled. This enables users to recycle steps that are not recyclable with "Recycle GS" options (i.e. HIN workflows) or to recycle steps further down the pipeline. Let's do an example using a `runTheMatrix.py` workflow (that would allow you to test it locally if you want). This would simulate the creatio a ticket with a TTbar noPU 2024 wf. Running (in, e.g., `CMSSW_14_1_0_pre4`):

`runTheMatrix.py -w upgrade -l 12834.0 --dryRun`

would dump

```bash
Preparing to run 12834.0 TTbar_14TeV+2024

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 12834.0_TTbar_14TeV+2024
 cmsDriver.py TTbar_14TeV_TuneCP5_cfi  -s GEN,SIM -n 10 --conditions auto:phase1_2024_realistic --beamspot DBrealistic --datatier GEN-SIM --eventcontent FEVTDEBUG --geometry DB:Extended --era Run3 --relval 9000,100 --fileout file:step1.root  > step1_TTbar_14TeV+2024.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 12834.0_TTbar_14TeV+2024
 cmsDriver.py step2  -s DIGI:pdigi_valid,L1,DIGI2RAW,HLT:@relval2024 --conditions auto:phase1_2024_realistic --datatier GEN-SIM-DIGI-RAW -n 10 --eventcontent FEVTDEBUGHLT --geometry DB:Extended --era Run3 --filein  file:step1.root  --fileout file:step2.root  > step2_TTbar_14TeV+2024.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 12834.0_TTbar_14TeV+2024
 cmsDriver.py step3  -s RAW2DIGI,L1Reco,RECO,RECOSIM,PAT,NANO,VALIDATION:@standardValidation+@miniAODValidation,DQM:@standardDQM+@ExtraHLT+@miniAODDQM+@nanoAODDQM --conditions auto:phase1_2024_realistic --datatier GEN-SIM-RECO,MINIAODSIM,NANOAODSIM,DQMIO -n 10 --eventcontent RECOSIM,MINIAODSIM,NANOEDMAODSIM,DQM --geometry DB:Extended --era Run3 --filein  file:step2.root  --fileout file:step3.root  > step3_TTbar_14TeV+2024.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 12834.0_TTbar_14TeV+2024
 cmsDriver.py step4  -s HARVESTING:@standardValidation+@standardDQM+@ExtraHLT+@miniAODValidation+@miniAODDQM+@nanoAODDQM --conditions auto:phase1_2024_realistic --mc  --geometry DB:Extended --scenario pp --filetype DQM --era Run3 -n 100  --filein file:step3_inDQM.root --fileout file:step4.root  > step4_TTbar_14TeV+2024.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 12834.0_TTbar_14TeV+2024
 cmsDriver.py step5  -s ALCA:SiPixelCalSingleMuonLoose+SiPixelCalSingleMuonTight+TkAlMuonIsolated+TkAlMinBias+MuAlOverlaps+EcalESAlign+TkAlZMuMu+TkAlDiMuonAndVertex+HcalCalHBHEMuonProducerFilter+TkAlUpsilonMuMu+TkAlJpsiMuMu+SiStripCalMinBias --conditions auto:phase1_2024_realistic --datatier ALCARECO -n 10 --eventcontent ALCARECO --geometry DB:Extended --filein file:step3.root --era Run3 --fileout file:step5.root  > step5_TTbar_14TeV+2024.log  2>&1
```

You can see that this wf has 5 steps, each taking as input the output of the previous one (excepted the GEN-SIM, of course). Then if, in the ticket creation, we specify `RECO` under `Recycle input of` the RelVal machine will remove all the steps before the one running `RECO` and will try to get the input sample for `step3` searching on DAS for ` /RelValTTbar_14TeV/GT_STRING/GEN-SIM-DIGI-RAW` where:

- `RelVal` is always prepended;
- `TTbar_14TeV` comes from the fragment;
- `GT_STRING` that may be:
  - "determined" by the RelVal machine as a combination of the parameters of the ticket (see the `Rewrite GT string` field description);
  - overwritten by the user with the `Rewrite GT string` field.
- `GEN-SIM-DIGI-RAW` comes from the fact that the step2 that produces the input to the RECO step produces that type of datatier (with `--datatier GEN-SIM-DIGI-RAW`).

***N.B.**: The RelVal machine checks for **any** step (-s) in the driver. So, in the example above, specifing `RAW2DIGI` would have had the same effect.*

[TODO: example of Recycle input]

### Rewrite GT string: PU and input datasets

#### The GT string

The GT string is the middle piece of a dataset name. E.g. for

`/RelValTTbar_14TeV/CMSSW_14_1_0_pre4-140X_mcRun3_2024_realistic_v11_STD_2024_noPU-v1/GEN-SIM-DIGI-RAW`

it's `CMSSW_14_1_0_pre4-140X_mcRun3_2024_realistic_v11_STD_2024_noPU-v1`. For each ticket you *usually* have only one GT string that is determined by the ticket parameters:

1. the first block is the release used. In the example: `CMSSW_14_1_0_pre4`.
   - if the sample has pileup in it (and it's not GEN-SIM, of course) `-PU_` is added; 
2. the second block is the GT used in the workflow. In the example the GT is the automatic one `auto:phase1_2024_realistic` that corresponds to `140X_mcRun3_2024_realistic_v11` in `CMSSW_14_1_0_pre4`;
3. the third part takes into account whatver is in the `Label` field;
4. the last is the version of the dataset `-vX`, incremented for each new dataset with exaclty the same name (the first dataset produced with the same name will be `-v1`). 

In a single ticket you may have wfs with or without pileup (so with or without the `-PU_` extra) or wfs with different versions due to sample previously produced. But both of these situations are quite rare.   

#### Rewrite GT string for a ticket

The Rewrite GT string field has a double use.

1. It maybe used to specify the middle string of the input dataset (if any) and it's particularly useful when recycling the inputs since it allows to target samples produced with a different release, or with a different GT. In this case the middle string is replaced as is and the input dataset will become

`/PrimaryDataset/OriginalGTString/DATATIER -> /PrimaryDataset/RewriteGTString/DATATIER`

2. It may also be used to overwrite the middle string of the PU input (if any). In this case a further refinment is done simming out `PU` from the remove GT string (mostly because the GEN-SIM MinBias used for the pileup input will not have that).

#### The default pileup inputs

When creating a wf that include PU `runTheMatrix.py` (and also it's PdmV counterpart) will automaticaly define the MinBias dataset needed and the "shape" of the PU reading them from cms-sw:

1. the GT string is defined in the [`defaultDataSets`](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/relval_steps.py#L4281-L4300) dictionary in which the keys are all the possible conditions of the upgrade matrix. This list corresponds to a set of GEN-SIM RelVal datasets available at T2_CH_CERN that we (as PdmV) should update from time to time. 
2. the type of 

Just to give an axample, running `runTheMatrix.py -w upgrade -l 13034.0 --dryRun` in `CMSSW_14_1_0_pre4` we get:

```bash
Preparing to run 13034.0 TTbar_14TeV+2024PU

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 13034.0_TTbar_14TeV+2024PU
 cmsDriver.py TTbar_14TeV_TuneCP5_cfi  -s GEN,SIM -n 10 --conditions auto:phase1_2024_realistic --beamspot DBrealistic --datatier GEN-SIM --eventcontent FEVTDEBUG --geometry DB:Extended --era Run3 --relval 9000,100 --fileout file:step1.root  > step1_TTbar_14TeV+2024PU.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 13034.0_TTbar_14TeV+2024PU
 cmsDriver.py step2  -s DIGI:pdigi_valid,L1,DIGI2RAW,HLT:@relval2024 --conditions auto:phase1_2024_realistic --datatier GEN-SIM-DIGI-RAW -n 10 --eventcontent FEVTDEBUGHLT --geometry DB:Extended --era Run3 --pileup Run3_Flat55To75_PoissonOOTPU --pileup_input das:/RelValMinBias_14TeV/CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v1/GEN-SIM --filein  file:step1.root  --fileout file:step2.root  > step2_TTbar_14TeV+2024PU.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 13034.0_TTbar_14TeV+2024PU
 cmsDriver.py step3  -s RAW2DIGI,L1Reco,RECO,RECOSIM,PAT,NANO,VALIDATION:@standardValidation+@miniAODValidation,DQM:@standardDQM+@ExtraHLT+@miniAODDQM+@nanoAODDQM --conditions auto:phase1_2024_realistic --datatier GEN-SIM-RECO,MINIAODSIM,NANOAODSIM,DQMIO -n 10 --eventcontent RECOSIM,MINIAODSIM,NANOEDMAODSIM,DQM --geometry DB:Extended --era Run3 --pileup Run3_Flat55To75_PoissonOOTPU --pileup_input das:/RelValMinBias_14TeV/CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v1/GEN-SIM --filein  file:step2.root  --fileout file:step3.root  > step3_TTbar_14TeV+2024PU.log  2>&1
 

# in: /lustre/home/adrianodif/pdmv/CMSSW_14_1_0_pre3 dryRun for 'cd 13034.0_TTbar_14TeV+2024PU
 cmsDriver.py step4  -s HARVESTING:@standardValidation+@standardDQM+@ExtraHLT+@miniAODValidation+@miniAODDQM+@nanoAODDQM --conditions auto:phase1_2024_realistic --mc  --geometry DB:Extended --scenario pp --filetype DQM --era Run3 -n 10 --pileup Run3_Flat55To75_PoissonOOTPU --pileup_input das:/RelValMinBias_14TeV/CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v1/GEN-SIM --filein file:step3_inDQM.root --fileout file:step4.root  > step4_TTbar_14TeV+2024PU.log  2>&1
 
13034.0_TTbar_14TeV+2024PU Step0-PASSED Step1-PASSED Step2-PASSED Step3-PASSED  - time date Sun Aug 18 07:40:52 2024-date Sun Aug 18 07:40:52 2024; exit: 0 0 0 0
1 1 1 1 tests passed, 0 0 0 0 failed
```

and the PU input is `/RelValMinBias_14TeV/CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v1/GEN-SIM` where:

- `CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v1` comes from the default GT string in [`CMSSW_14_1_0_pre4`](https://github.com/cms-sw/cmssw/blob/CMSSW_14_1_0_pre3/Configuration/PyReleaseValidation/python/relval_steps.py#L4182C1-L4182C90) being:  
```python
defaultDataSets['2024']='CMSSW_14_0_0_pre3-140X_mcRun3_2024_realistic_v1_STD_2024_noPU-v'
``` 
- `RelValMinBias_14TeV` input and `Run3_Flat55To75_PoissonOOTPU` shape come from the [if branch here](https://github.com/cms-sw/cmssw/blob/CMSSW_14_1_0_pre4/Configuration/PyReleaseValidation/python/relval_steps.py#L4182C1-L4182C90):

```python
[...]
elif '2021' in ds or '2023' in ds or '2024' in ds:
        if 'FS' not in ds:
            PUDataSets[ds]={'-n':10,'--pileup':'Run3_Flat55To75_PoissonOOTPU','--pileup_input':'das:/RelValMinBias_14TeV/%s/GEN-SIM'%(name,)}
        else:
            PUDataSets[ds]={'-n':10,'--pileup':'Run3_Flat55To75_PoissonOOTPU','--pileup_input':'das:/RelValMinBias_14TeV/%s/GEN-SIM-RECO'%(name,)}
[...]
```

(where, just for curiosity, `FS` stands for `FastSim`).

***N.B.**: in this example the sample in input for CMSSW_14_1_0_pre4 are not particularly updated, being produced in 14_0_0_pre3. It is always good to keep those strings as updated as possible and it's up to PdmV to do that (in coordination with Upgrade SW for Phase2 samples).*

### SCRAM ARCH
`SCRAM_ARCH` stands for scram_architecture, it's an enviroment variable and the current default for `14_1_X` releases is `el8_amd64_gcc12`. It is composed by three pieces:
- the operative system to be used (`el8`);
- the CPU microarchitecture (`amd64`);
- the gcc compiler version (`gcc12`).

The current default `SCRAM_ARCH` is `el8_amd64_gcc12` 
When setting up CMSSW environment to run `run_the_matrix_pdmv.py` the RelVal machine will use default SCRAM arch of the CMSSW release specified in the ticket. You can check for the default SCRAM arch for each release [here](https://cmssdt.cern.ch/SDT/cgi-bin/ReleasesXML?anytype=1).
 
The "SCRAM arch" is used basically overwrite the default setting. If the field is empty, default value will be used. If field is not empty, specified value will be used when setting up the environment.

*Example: if ticket CMSSW release is set to CMSSW_14_1_0_pre4 and SCRAM arch field is empty, then `el8_amd64_gcc12` will be used. However, if there is a need to use different SCRAM arch, simply fill the field with it ,e.g. `el9_amd64_gcc12` and this value will be propagated to all created RelVals. This is used when we want to do some technical validations for new OS, new CPU architectures or new gcc versions.*


## Summary Table

Find here the summary table for all the fields you can set when creating a ticket (as of August 2024).

|  <div style="width:100px">**Variable**</div> | <div style="width:200px">**Description**</div>                                                                                                                      |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Batch name**                               | Just the name of the ticket identifing the set of RelVals.                                                                                                                                              |
| **CMSSW Release**                            | The CMSSW release to be used. Only pre-releases or closed releases  may be used here (no IBs).                                                                         |
| **Command**                                  | An additional string that will be added to all cmsDrivers commands of created RelVals.                                                                              |
| **Command Steps**                            | List of steps that should get the command above, e.g. `GEN,SIM,DIGI`. If empty, it will be applied to all steps                                                     |
| **CPU Cores**                                | Number of CPU cores that will be propagated to all created RelVals (keep it $\leq 8$).                                                                              |
| **Events Factor**                            | A multiplier factor for the number of events to be processed.                                                                                                       |
| **GPU**                                      | Indicate whether GPU should be used to run the RelVal steps. Steps can be indicated in "GPU Steps" field. Possible `forbidden`, `optional`,`required`.              |
| **Label**                                    | Label that will be propagated to each created RelVal and will be appended to the GT string (so the output dataset will be `/Data/GTString+label/DATATIER`).   |
| **Matrix**                                   | Type of RelVal: `standard`, `upgrade`, `premix`,`pileup`, etc.. It is equivalent to the `-w` option for `runTheMatrix.py`.                                                |
| **Memory**                                   | Memory in MB to be allocated for each RelVal wf.                                                                                                                    |
| **Notes**                                    | Just add here any useful information about this batch.                                                                                                              |
| **Recycle GS**                               | Flag indicating whether to try and recycle first step by looking for a RelVal step as INPUT.                                                                        |
| **Recycle input of**                         | This allows to specify a RelVal step which should have its input recycled, i.e. re-used as input the proper dataset instead of producing it.                        |
| **Rewrite GT String**                        | If specified, this string will be used to rewrite middle part of input dataset and `pileup_input` needed by the RelVals: so `/Dataset/THIS_PART==GTString/DATATIER` |
| **Sample Tag**                               | Just a tag to group similar tickets together. Useful to navigate through tickets.                                                                                   |
| **SCRAM Arch**                               | If specified, overwrite default production scram arch of release with this value.                                                                                   |
| **Streams**                                  | Number of streams (keep it 2 or less, unless you know what you are doing).                                                                                                  |
| **Workflow IDs**                             | List of workflow ids that specify which RelVals will be created from the ticket.                                                                                    |

**[Table1: List of parameters for a ticket]**



