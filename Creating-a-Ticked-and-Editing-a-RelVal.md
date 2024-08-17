In this guide you will understand how to create a new ticket, create the RelVals for that ticket and modify them. As a first step go to the [RelVal Tickets page](https://cms-pdmv-prod.web.cern.ch/relval/tickets)

<img width="700" alt="image" align="center" src="https://github.com/user-attachments/assets/c1efeed3-f5ea-4f22-b658-f0a25a2702d3">


## Create a Ticket

<img width="400" alt="ticket" align="right" src="https://github.com/user-attachments/assets/a0e31981-b21a-4b1b-9830-a442bf996cfc">


Tickets are the way to easily create a set of RelVals (i.e. workflows) with a specific release and the same metadata such as number of cores,  the scram architecture, the memory allocated. Ticket itself is a one-use-only object - when ticket is created, it can be then used to create RelVals and after that it is there only for the bookkeeping purposes or to abort the already submitted workflows. 

A ticket can be seen as the runTheMatrix.py command - a single instance creates and submits multiple RelVals with identical metadata. Most of ticket attributes directly represent runTheMatrix.py arguments.

*Note: RelVal machine DOES NOT use runTheMatrix.py itself, but uses same source of information - RelVal matrices. RelVal machine uses alternative script - [run_the_matrix_pdmv.py](https://github.com/cms-PdmV/RelVal/blob/master/core/utils/run_the_matrix_pdmv.py) - to dump the cmsDriver arguments from CMSSW.*

To create a ticket you can use two ways (circled in red above):
1. you can create a ticket from scratch by clicking "New Ticket" in the bottom left;
2. you can clone an existing one by using the "Clone" button.

Either way you will see a form like the one right here. All the entries are listed and explained in the table below. Let's see in detail few of them.

*Note: Once the ticket RelVals have been created, if a RelVal needs to be created, one will need to create new ticket from scratch. *

### Workflow IDs to cmsDriver arguments

Workflow IDs are converted to actual cmsDriver.py commands using matrices in CMSSW. CMSSW release specified in the ticket will be used to get these matrices, so some wokflows IDs might not be present in some releases.
There are a multiple matrices available, e.g. standard, upgrade, generator, etc. Based on chosen matrix in a ticket, appropriate file will be used to fetch workflow steps from workflow IDs. These files [are available here](https://github.com/cms-sw/cmssw/tree/master/Configuration/PyReleaseValidation/python). If matrix is standard, then relval_standard.py file will be used to fetch workflows, if it's upgrade, then relval_upgrade.py, etc.
Once workflow's list of step names is fetched from the matrix file, [this file](https://github.com/cms-sw/cmssw/blob/master/Configuration/PyReleaseValidation/python/relval_steps.py) is used to convert step names to actual cmsDriver arguments. These arguments are then downloaded to RelVal machine and used to generate RelVal objects.
All of this is done in lxplus by checking out the ticket's CMSSW release and then running [run_the_matrix_pdmv.py](https://github.com/cms-PdmV/RelVal/blob/master/core/utils/run_the_matrix_pdmv.py) script to dump the info. This happens in the background and is not visible to the user.
Recycle GS
If Recycle GS option is selected, RelVal run_the_matrix_pdmv.py will add INPUT suffix to first step name of each workflow and will try to fetch the step with INPUT in the name. For example if step names of a workflow are as follows: RunMuonEG2018B, HLTDR2_2018, RECODR2_2018reHLT, HARVEST2018 then script will try to fetch steps with these names: RunMuonEG2018BINPUT, HLTDR2_2018, RECODR2_2018reHLT, HARVEST2018.

### Recycle input of ...

"Recycle input of" field allows to specify a RelVal step which should have its input recycled. This enables users to recycle steps that are not recyclable with "Recycle GS" options (i.e. HIN workflows) or to recycle steps further down the pipeline, for example to recycle DIGI and run RECO-only RelVals. If it is specified, RelVal machine [when creating relvals from ticket] will fetch workflow info from appropriate matrix as usual, but then remove all the RelVal steps before the specified step while keeping in memory last removed step. For example if "Recycle input of" has DIGI, all RelVal steps before DIGI will be removed and GEN-SIM will be kept in memory as a "step to be recycled", if it's RECO, all RelVal steps up to RECO will be removed and DIGI will be kept in memory as "step to be recycled". RelVal machine will try to find an existing dataset that was already produced by "step to be recycled". Dataset's name will be built based on RelVal name, CMSSW release, processing string and datatier. Datatier will be the last --datatier specified in "step to be recycled". If multiple versions of the dataset will be found, newest one will be used.
If "Rewrite GT string" is also specified, it will be used instead of the CMSSW release and processing string while looking for a dataset to be recycled.
If "Recycle GS" is checked, it will be ignored and recycling will be based only on "Recycle input of" logic.
Example: ticket's release is CMSSW_12_0_0, workflow's name is TTbar_14TeV, step to "Recycle input of" is RECO. When creating the RelVal, GEN-SIM and DIGI steps will be removed and replaced with a recycled dataset of DIGI step as input for the RECO step. auto: conditions will be automatically resolved to a GT. Recycled dataset will be queried with (note the * for dataset version): /RelValTTbar_14TeV/CMSSW_12_0_0-113X_mcRun4_realistic_v7-v*/GEN-SIM-DIGI-RAW. Datatier isGEN-SIM-DIGI-RAW because the last (and only) --datatier of the DIGI step is GEN-SIM-DIGI-RAW. If the "Rewrite GT string" was specified, e.g. ABCD, the query would have looked like RelValTTbar_14TeV/ABCD/GEN-SIM-DIGI-RAW.

### Rewrite GT string

If Rewrite GT string field is not empty, it will be used to overwrite the middle part of input dataset (if it exists) and middle part of pileup_input of each step (if it exists). There is a small logic difference when changing input dataset and pileup dataset:
For input dataset, the middle part is replaced with as-is Rewrite GT value, e.g. if Rewrite GT string value is AABBCC, and input dataset is /PrimaryDS/EraGlobalTagPS/DATATIER then it will be changed to /PrimaryDS/AABBCC/DATATIER.
For pileup dataset, PU_ is removed from Rewrite GT value first (if it was there) and only then middle part is replaced with this vale, e.g. if Rewrite GT string value is A-PU_BBBCCC and pileup_input is /PrimaryDS/EraGlobalTagPS/DATATIER then it will be changed to /PrimaryDS/A-BBBCCC/DATATIER and newest version of /PrimaryDS/A-BBBCCC-vX/DATATIER will be fetched and used, where X is the version.
This feature is useful when globaltag specified in RelVal steps file is not up to date and would have to be changed for each created RelVal.

### SCRAM arch
When setting up CMSSW environment to run run_the_matrix_pdmv.py RelVal machine will use default SCRAM arch of the CMSSW release specified in the ticket. Default SCRAM arch for each release can be found here: https://cmssdt.cern.ch/SDT/cgi-bin/ReleasesXML?anytype=1. 
It is possible to override this default SCRAM arch lookup by specifying a SCRAM arch in the "SCRAM arch" field. If the field is empty, default value will be used. If field is not empty, specified value will be used when setting up the environment.
Example: if ticket CMSSW release is set to CMSSW_12_0_0_pre4 and SCRAM arch field is empty, then slc7_amd64_gcc900 will be used. However, if there is a need to use different SCRAM arch, e.g. slc7_amd64_gcc10 then this can be achieved by putting slc7_amd64_gcc10 in ticket's SCRAM arch field.
SCRAM arch value (either specified or empty field) will be propagated to all created RelVals.


### Summary Table

|  <div style="width:100px">**Variable**</div> | <div style="width:200px">**Description**</div>                                                                                                                      |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Batch name**                               | Just the name of the                                                                                                                                                |
| **CMSSW Release**                            | The CMSSW release to be used. Only pre-releases or full releases may be used here (no IBs).                                                                         |
| **Command**                                  | An additional string that will be added to all cmsDrivers commands of created RelVals.                                                                              |
| **Command Steps**                            | List of steps that should get the command above, e.g. `GEN,SIM,DIGI`. If empty, it will be applied to all steps                                                     |
| **CPU Cores**                                | Number of CPU cores that will be propagated to all created RelVals (keep it $\leq 8$).                                                                              |
| **Events Factor**                            | A multiplier factor for the number of events to be processed.                                                                                                       |
| **GPU**                                      | Indicate whether GPU should be used to run the RelVal steps. Steps can be indicated in "GPU Steps" field. Possible `forbidden`, `optional`,`required`.              |
| **Label**                                    | Label that will be propagated to each created RelVal and will be appended to the GT string (so the output dataset will be `/Data/CMSSWVersion+GT+label/DATATIER`.   |
| **Matrix**                                   | Type of RelVal: `standard`, `upgrade`, `premix`,`pileup`. It is equivalent to the `-w` option for `runTheMatrix.py`.                                                |
| **Memory**                                   | Memory in MB to be allocated for each RelVal wf.                                                                                                                    |
| **Notes**                                    | Just add here any useful information about this batch.                                                                                                              |
| **Recycle GS**                               | Flag indicating whether to try and recycle first step by looking for a RelVal step as INPUT.                                                                        |
| **Recycle input of**                         | This allows to specify a RelVal step which should have its input recycled, i.e. re-used as input the proper dataset instead of producing it.                        |
| **Rewrite GT String**                        | If specified, this string will be used to rewrite middle part of input dataset and `pileup_input` needed by the RelVals: so `/Dataset/THIS_PART==GTString/DATATIER` |
| **Sample Tag**                               | Just a tag to group similar tickets together. Useful to navigate through tickets.                                                                                   |
| **SCRAM Arch**                               | If specified, overwrite default production scram arch of release with this value.                                                                                   |
| **Streams**                                  | Number of streams (keep it 2, unless you know what you are doing).                                                                                                  |
| **Workflow IDs**                             | List of workflow ids that specify which RelVals will be created from the ticket.                                                                                    |

[Table1: List of parameters for a ticket]



