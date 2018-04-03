Welcome to the webledgerservice wiki!

# Project description

## Implementation of The Web Ledger Protocol 1.0
 A format and protocol for decentralized ledgers on the Web
 [https://w3c.github.io/web-ledger/](https://w3c.github.io/web-ledger/)



## Service listing

| Service                  	| Example URL                        	| Description                                 	|
|--------------------------	|------------------------------------	|---------------------------------------------	|
| ledgerAgentCreateService 	| POST /ledger-agents                	| Create a ledger agent.                      	|
| ledgerAgentListService   	| GET /ledger-agents                 	| Get all ledger agents.                      	|
| ledgerAgentStatusService 	| GET /ledger-agents/{agent}         	| Get the current status of the ledger agent. 	|
| ledgerEventService       	| POST /ledger-agents/{agent}/events 	| Request the addition of an event to ledger. 	|
| ledgerBlockService       	| GET /ledger-agents/{agent}/blocks  	| Get a specific block from the ledger.       	|
| ledgerQueryService       	| GET /ledger-agents/{agent}/query   	| Query the current state of the ledger.      	|


##Wiki Contents

[Serverless API](https://github.com/asteriusj/webledgerservice/wiki/Serverless-API)

[W3C Terminology] (https://github.com/asteriusj/webledgerservice/wiki/W3C-Terminology)

[W3C Data Model](https://github.com/asteriusj/webledgerservice/wiki/W3C-Data-Model)

[W3C Ledger-Agent-HTTP-API](https://github.com/asteriusj/webledgerservice/wiki/W3C-Ledger-Agent-HTTP-API)
