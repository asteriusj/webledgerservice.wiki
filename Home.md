Welcome to the webledgerservice wiki!

# Project description

# [webledgerservice](https://github.com/asteriusj/webledgerservice)

An Implementation of The Web Ledger Protocol 1.0

A format and protocol for decentralized ledgers on the Web 
[https://w3c.github.io/web-ledger/](https://w3c.github.io/web-ledger/)

This is a W3C Community Group Draft Report

This specification was published by the [W3C Blockchain Community Group](http://www.w3.org/community/blockchain/) on 01 March 2018.

The [Source code](https://github.com/w3c/web-ledger/tree/master/) for the specification can be found on Github.

## Objective

The objective of the webledgerservice project is to build an implemetatyion of the Ledger Agent HTTP API endpoints as defined by the specification.

Such an implemetation can be used as a simple 'standardized' example of open source blockchain technology components.

The near term motivation is to use the components as part of a master data management system interagation event logging function. 

The function will also incorporate data source provenence information and the log will provide a tracaable and immutable record of system intergation activity.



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
