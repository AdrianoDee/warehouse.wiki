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

Either way you will see a form like the one right here. The entries are listed in the table below.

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

*Note: Once the ticket RelVals have been created, if a RelVal needs to be created, one will need to create new ticket from scratch. *


