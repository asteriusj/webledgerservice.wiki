[https://w3c.github.io/web-ledger/#terminology](https://w3c.github.io/web-ledger/#terminology)

2\. Terminology
---------------

block

A data structure that contains one or more [ledger](#dfn-cryptographic-ledger) [events](#dfn-event).

blockchain

A [ledger](#dfn-cryptographic-ledger) containing a series of [blocks](#dfn-block) where the ordering of the blocks can be mathematically proven to be correct.

consensus algorithm

An algorithm that enables multiple nodes in a network to make a decision in a deterministic fashion.

cryptographic ledger

A method of recording changes in a [state machine](#dfn-state-machine) where the accuracy of the ledger can be mathematically proven to be correct.

decentralized system

A system in which lower level components operate on local information to accomplish global goals. For example, an ant colony is a decentralized system as there is no central control determining when food must be collected or how new tunnels should be excavated.

decentralized ledger

A [cryptographic ledger](#dfn-cryptographic-ledger) that uses a [consensus algorithm](#dfn-consensus-algorithm) that enables a network of [ledger nodes](#dfn-ledger-node) to come to consensus in a decentralized yet deterministic fashion.

event

Any data recorded in a [ledger](#dfn-cryptographic-ledger) that changes the [state machine](#dfn-state-machine).

genesis event

The first entry in a [ledger](#dfn-cryptographic-ledger). This event may be placed into the first [block](#dfn-block), which is typically called the genesis block.

ledger agent

A software program that instructs a [ledger node](#dfn-ledger-node) to perform specific actions such as reading or writing data.

ledger node

A software program that reads and writes from particular instance of a [ledger](#dfn-cryptographic-ledger) by executing algorithms according to the rules of the ledger. The ledger node may be instructed to perform actions on the ledger by a [ledger agent](#dfn-ledger-agent).

state machine

A system that when given a particular input changes from one internal state to another internal state. For example, a computer system that operates a light bulb starts with the light state set to off. When an input to turn the light on is given, the internal computer system state sets the light state to on, thus illuminating the light bulb.