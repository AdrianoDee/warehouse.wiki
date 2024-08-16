In this guide you will understand how to create a new ticket, create the RelVals for that ticket and modify them. As a first step go to the [RelVal Tickets page](https://cms-pdmv-prod.web.cern.ch/relval/tickets)

<img width="700" alt="image" align="center" src="https://github.com/user-attachments/assets/c1efeed3-f5ea-4f22-b658-f0a25a2702d3">


## Create a Ticket

Tickets are the way to easily create a set of RelVals (i.e. workflows) with a specific release and the same metadata such as number of cores,  the scram architecture, the memory allocated. Ticket itself is a one-use-only object - when ticket is created, it can be then used to create RelVals and after that it is there only for the bookkeeping purposes or to abort the already submitted workflows. 

A ticket can be seen as the runTheMatrix.py command - a single instance creates and submits multiple RelVals with identical metadata. Most of ticket attributes directly represent runTheMatrix.py arguments.

*Note: RelVal machine DOES NOT use runTheMatrix.py itself, but uses same source of information - RelVal matrices. RelVal machine uses alternative script - [run_the_matrix_pdmv.py](https://github.com/cms-PdmV/RelVal/blob/master/core/utils/run_the_matrix_pdmv.py) - to dump the cmsDriver arguments from CMSSW.*

<img width="400" alt="ticket" align="right" src="https://github.com/user-attachments/assets/a0e31981-b21a-4b1b-9830-a442bf996cfc">

To create a ticket you can use two ways (circled in red above):
1. you can create a ticket from scratch by clicking "New Ticket" in the bottom left;
2. you can clone an existing one by using the "Clone" button.

Either way you will see a form like the one right here. The entries are:

* Batch name
* CMSSW Release
* Command (-command)
* Command Steps
* CPU Cores (-t)
* Events Factor
* GPU
* Label (-label)
* Matrix (-what)
* Memory


*Note: Once the ticket RelVals have been created, if a RelVal needs to be created, one will need to create new ticket from scratch. *


