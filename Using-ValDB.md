# Campaign Description Templates/Examples

Find here a set of campaign descriptions for the standard validations for Run3 (pp+HIN), Phase2 and Data. These are just examples you may adapt to your case. But do as you prefer, of course! Note that while `cmsTalk` renders markdown (that is used here), the valDB description field doesn't. So it's still useful to keep the link on the bottom as a bibliography. There are some notes all around wrapped in comments.

## Run3 Campaign

```
### Goal: 
- This is a regular validation campaign for Run3 conditions MC.
- The general goals in the comparison between the target and reference are listed in the link [1.1]. 
- Relative priority for various campaigns and validation instructions are listed in the twiki [1.2] 

### Notes and relval/relmon info: 
- We have produced the relvals with the reduced workflow list according to the interested groups and details of workflows can be found in the Google sheet [2.1] 
- This campaign contains a standard set of 
    - 32 noPU standard Run3: recylced GEN-SIM from 14_1_0_pre4. [2.2]
    - 32 PU standard Run3: regenerated GEN-SIM. [2.3]
    - 32 PU standard Run3 for which the RECO step only has been run on top of 14_1_0_pre4 GEN-SIM-DIGI-RAW (labelled *RecoOnly*). [2.4]
    - 12 BPH noPU workflows: regenerated GEN-SIM [2.5]
    - 12 BPH PU workflows: regenerated GEN-SIM. [2.6]
    - 5 HIN noPU workflows: recylced GEN-SIM from 14_1_0_pre4. [2.7]
    - 3 HIN PU workflows. [2.8]
- Check the links provided for more informations on the workflows and the samples. Look at the latest two columns for the output datasets and the wfs status. From there you can also access the Stat2 page for each workflow.
- All the samples uses the latest 2024 conditions: 140X_mcRun3_2024_realistic_v11.

### Relmon Comparisons:
- Standard Run3 PU/noPU [3.1]
- RecoOnly PU Run3 [3.2] 
- HIN noPU/PU: [3.3]
- BPH samples: [3.4]

### GT differences:
No GT difference. For both releases the auto:phase1_2024_realistic corresponds to 140X_mcRun3_2024_realistic_v11.

### Release note:[4]
### ValDB:[5]

### Links :
*Basic infos* 
[1.1] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction#Introduction_general_goals_of_a 
[1.2] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction 
[2.1] https://docs.google.com/spreadsheets/d/1ScXr8c2iAHr8SpHlkQw0-EB5w6U-5bYtEwUDdjNwhG0/edit#gid=0 

*Workflows*
[2.2] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_2024_noPU-00002&shown=1082239&page=0&limit=50
[2.3] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_2024_PU-00001&shown=1082239&page=0&limit=50
[2.4] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_2024_PU_RecoOnly-00002&shown=1082239&page=0&limit=50
[2.5] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_BPH81_2024_noPU_Reference-00001&shown=1082239&page=0&limit=50
[2.6] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_BPH81_2024_PU-00001&shown=1082239&page=0&limit=50
[2.7] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_HIN_noPU-00002&shown=1082239&page=0&limit=50
[2.8] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Run3_HIN_PU-00001&shown=1082239&page=0&limit=50

<!--- (*Note: the `shown=1082239` settings allows to show the Workflows status and Output Datasets*) --->

*RelMons*
[3.1] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre5vs14_1_0_pre4_2024 (the first hit)
[3.2] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre5vs14_1_0_pre4_2024_RecoOnly
[3.3] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre5vs14_1_0_pre4_2024_HIN
[3.4] https://cms-pdmv-prod.web.cern.ch/relmonservice/?page=0&q=14_1_0_pre5vs14_1_0_pre4_2024_BPH

*Miscs*
[4] https://github.com/cms-sw/cmssw/releases/CMSSW_14_1_0_pre5
[5] https://cms-pdmv-prod.web.cern.ch/valdb/campaigns/14_1_0_pre5_2024
```
## Phase2 Campaign 

```
### Goal: 
- This is a regular validation campaign for Phase2 conditions MC.
- The geometry used is the current baseline: D110.
- The general goals in the comparison between the target and reference are listed in the link [1.1]. 
- Relative priority for various campaigns and validation instructions are listed in the twiki [1.2] 

### Notes and relval/relmon info: 
- We have produced the relvals with the reduced workflow list according to the interested groups and details of workflows can be found in the Google sheet [2.1] 
- This campaign contains a standard set of 
    - 40 noPU standard Phase2: recylced GEN-SIM from 14_1_0_pre4. [2.2]
    - 40 PU200 standard Phase2: regenerated GEN-SIM. [2.3]
    - 40 PU200 standard Phase2 for which the RECO step only has been run on top of 14_1_0_pre4 GEN-SIM-DIGI-RAW (labelled *RecoOnly*). [2.4]
- NOTE: due to the CERN T0 starving T2 resources the production has been slower than usual. Few of the standard PU samples are still finising. We will ping you on the relevant channels. 
- Check the links provided for more informations on the workflows and the samples. Look at the latest two columns for the output datasets and the wfs status. From there you can also access the Stat2 page for each workflow.
- All the samples uses the latest 2024 conditions: 140X_mcRun4_realistic_v4.

### Relmon Comparisons:
- Standard Phase2 PU/noPU [3.1]
- RecoOnly PU Phase2 [3.2] 

### GT differences:
No GT difference. For both releases the auto:phase2_realistic_T33 corresponds to 140X_mcRun4_realistic_v4.

### Release note:[4]
### ValDB:[5]

### Contacts
You can reach us either commenting here, on valDB, on Mattermost [6] or writing to cms-ppd-pdmv-val-admin@cern.ch

### Links :
*Basic infos* 
[1.1] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction#Introduction_general_goals_of_a 
[1.2] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction 
[2.1] https://docs.google.com/spreadsheets/d/1ScXr8c2iAHr8SpHlkQw0-EB5w6U-5bYtEwUDdjNwhG0/edit#gid=0 

*Workflows*
[2.2] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Phase2_2024_noPU-00002&shown=1082239&page=0&limit=50
[2.3] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Phase2_2026D110_PU-00004&shown=1082239&page=0&limit=50
[2.4] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Phase2_2024_PU_RecoOnly-00002&shown=1082239&page=0&limit=50

*RelMons*
[3.1] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre5vs14_1_0_pre4_Phase2 (the first hit)
[3.2] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre5vs14_1_0_pre4_Phase2_RecoOnly

*Miscs*
[4] https://github.com/cms-sw/cmssw/releases/CMSSW_14_1_0_pre5
[5] https://cms-pdmv-prod.web.cern.ch/valdb/campaigns/14_1_0_pre5_2024
[6] https://mattermost.web.cern.ch/cms-ppd/channels/ppd-validations
```

## Data Campaign

```
### Goal: 
- This is a regular validation campaign for Run3 (2022 and 2023) data.
- We have rerun the chain from the HLT step up to the DQM on top of the data RAW. 
- The general goals in the comparison between the target and reference are listed in the link [1.1]. 
- Relative priority for various campaigns and validation instructions are listed in the twiki [1.2] 

### Notes and relval/relmon info: 
- We have produced the relvals with the reduced workflow list according to the interested groups and details of workflows can be found in the Google sheet [2.1] 
- This campaign contains a standard set of 
    - 28 workflows for 2022. [2.2]
    - 16 workflows for 2023. [2.3]
- Check the links provided for more informations on the workflows and the samples. Look at the latest two columns for the output datasets and the wfs status. From there you can also access the Stat2 page for each workflow.

### Conditions
- 2023:
 - HLT: 141X_dataRun3_HLT_frozen_v1
 - Offline: 141X_dataRun3_Prompt_frozen_v1
- 2022:
 - HLT: 141X_dataRun3_HLT_frozen_v1
 - Offline: 140X_dataRun3_v4

### Relmon Comparisons:
- Data 2022 [3.1]
- Data 2023 [3.2] 

### GT differences:
GT changes w.r.t. CMSSW_14_1_0_pre4 documented in the cms-sw PR [4]

<!--- (*Note: usually there will be a PR describing the GT updates. If not you can use confDB to check for variations and post the link here*) --->

### Release note:[5]
### ValDB:[6]

### Contacts
You can reach us either commenting here, on valDB, on Mattermost [7] or writing to cms-ppd-pdmv-val-admin@cern.ch

### Links :
*Basic infos* 
[1.1] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction#Introduction_general_goals_of_a 
[1.2] https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRelValValidatorInstruction 
[2.1] https://docs.google.com/spreadsheets/d/1ScXr8c2iAHr8SpHlkQw0-EB5w6U-5bYtEwUDdjNwhG0/edit#gid=0 

*Workflows*
[2.2] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Data_Run3_2022_Data-00001&shown=1082239&page=0&limit=50
[2.3] https://cms-pdmv-prod.web.cern.ch/relval/relvals?ticket=CMSSW_14_1_0_pre5__Data_Run3_2023_Data-00001&shown=1082239&page=0&limit=50

*RelMons*
[3.1] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre6vs14_1_0_pre5_Data2022
[3.2] https://cms-pdmv-prod.web.cern.ch/relmon/?q=14_1_0_pre6vs14_1_0_pre5_Data2023

*Conditions*
[4] https://github.com/cms-sw/cmssw/pull/45220

*Miscs*
[5] https://github.com/cms-sw/cmssw/releases/CMSSW_14_1_0_pre5
[6] https://cms-pdmv-prod.web.cern.ch/valdb/campaigns/14_1_0_pre5_2024
[7] https://mattermost.web.cern.ch/cms-ppd/channels/ppd-validations
```