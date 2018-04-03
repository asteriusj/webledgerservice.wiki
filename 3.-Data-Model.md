[https://w3c.github.io/web-ledger/#data-model](https://w3c.github.io/web-ledger/#data-model)

3\. Data Model
--------------

To provide the greatest amount of flexibility, the data model is a graph. If a formalized data model is desired, RDF may be utilized but is not necessary.

To ensure that the syntax will be easily adopted by developers, and supports a graph-based data model, it is _RECOMMENDED_ that the implementation syntax is JSON-LD (or similarly compatible syntax). Other RDF-compatible syntaxes _MAY_ also be used to express the ledger semantics. This ensures that the syntax is processable by widely adopted JSON tooling while also ensuring that the data model is robust enough to handle decentralized extensibility without name clashes or conflicts.

A ledger consists of a series of entries. This section outlines the basic types of entries that all Web Ledgers support. A particular Web Ledger _MAY_ contain more than these basic entries.

### 3.1 Blocks

A [block](#dfn-block) contains one or more changes to the [state machine](#dfn-state-machine). Blocks are typically used as a storage optimization to bundle a set of changes to the [state machine](#dfn-state-machine). There can be many types of blocks. This specification details the basic set of blocks that all Web Ledgers may express.

### 3.2 Configuration Block

A configuration block specifies which software algorithms should be applied when processing a particular Web Ledger. The first entry in a Ledger is typically an entry called a [genesis block](#dfn-genesis-block). The genesis block has the following basic layout:

Example 1: Example genesis block

{
  "@context": "https://w3id.org/web-ledger/v1",
  "id": BLOCK_ID,
  "type": "LedgerConfigurationBlock",
  "ledgerConfig": {
    "id": LEDGER_ID,
    "type": "LedgerConfiguration",
    "name": "example",
    "description": "This is an example ledger.",
    "storageMechanism": STORAGE\_DATA\_STRUCTURE,
    "consensusAlgorithm": CONSENSUS_ALGORITHM,
  "previousBlock": {
    "hash": "urn:sha256:0000000000000000000000000000000000000000000000000000000000000000" },
  "signature": SIGNATURE_VALUE }

In the example above, `LEDGER_ID` is used to uniquely identify the ledger (e.g. `did:f6ea280f-8011-4502-a29f-464954de3427`). `BLOCK_ID` is used to uniquely identify the [block](#dfn-block) in the ledger (e.g. `did:f6ea280f-8011-4502-a29f-464954de3427/blocks/1`. `STORAGE_DATA_STRUCTURE` is used to identify the storage mechanism that is used in the ledger (e.g. `SequentialList`) so that serializing and deserializing the contents of the ledger remains consistent across ledgers. `SIGNATURE_VALUE` is used to perform the cryptographic proof that the ledger block was created by the entity identified in the signature. A more complete [example of a genesis block](#example-genesis-block) is available in the appendix.

A standard configuration block update only differs from a genesis block in that the `previousBlock` value refers to the block before the current block:

Example 2: Example configuration block update

{
  "@context": "https://w3id.org/web-ledger/v1",
  "id": BLOCK_ID,
  "type": "LedgerConfigurationBlock",
  "ledgerConfig": {
    "id": LEDGER_ID,
    "type": "LedgerConfiguration",
    "name": "example",
    "description": "This is an example ledger.",
    "storageMechanism": STORAGE\_DATA\_STRUCTURE,
    "consensusAlgorithm": CONSENSUS_ALGORITHM,
  "previousBlock": {
    "id": PREVIOUS\_BLOCK\_ID,
    "hash": PREVIOUS\_BLOCK\_HASH },
  "signature": SIGNATURE_VALUE }

The `PREVIOUS_BLOCK_ID` is the identifier of the previous block in the ledger (e.g. `did:f6ea280f-8011-4502-a29f-464954de3427/blocks/1`) and the `PREVIOUS_BLOCK_HASH` value (e.g. `urn:sha256:abd465d34f7a3f0f7d849550eb9fc32c17d12881da6b524da0a96e12cc984538` is a hash of the previous block in the ledger.

### 3.3 Storage Block

A storage block stores data in a ledger and has the following general layout:

Example 3: Example storage event entry

{
  "@context": \["https://w3id.org/web-ledger/v1", MARKET\_VERTICAL\_CONTEXT\],
  "id": BLOCK_ID,
  "type": "LedgerStorageBlock",
  "setObject": \[ OBJECTS \],
  "previousBlock": {
    "id": PREVIOUS\_BLOCK\_ID
    "hash": PREVIOUS\_BLOCK\_HASH },
  "signature": SIGNATURE_VALUE }

When storing data in the ledger, one may use a `MARKET_VERTICAL_CONTEXT` to add semantics to the objects stored in `OBJECTS` (e.g. `https://w3id.org/vaccinations/v1`). `OBJECTS` are one or more JSON objects that can be stored in the ledger. It is expected that each object has a unique identifier to enable searching based on that identifier. A detailed [example of a storage event](example-storage-block) is included in the appendix.

### 3.4 Consensus Block

Issue 1: Consensus feature is highly experimental

It's currently not specified in a configuration event how often consensus events should occur. The options are: per event, or every N events. This is an active area of research and debate.

A consensus event is an assertion that there is agreement on a subset of entries in a ledger. Some ledgers do not require consensus events as each event establishes an acceptable level of consensus. Other ledgers require consensus events after a pre-determined amount of time. An example of the basic layout of a consensus event is shown below:

Example 4: Example storage event entry

{
  "@context": "https://w3id.org/web-ledger/v1",
  "id": BLOCK_ID,
  "type": "ConsensusBlock",
  "previousBlock": {
    "id": PREVIOUS\_BLOCK\_ID
    "hash": PREVIOUS\_BLOCK\_HASH },
  "signature": \[ SIGNATURES \] }

A consensus event has a relatively simple definition. It consists of a number of `SIGNATURES` from notaries as determined by the previous configuration event. A more complete [example of a consensus event](#example-consensus-block) is located in the appendix.

### 3.5 Checkpoint Block

A checkpoint event may be used to quickly bootstrap new mirrors for a ledger. An example of the basic layout of a checkpoint event is shown below:

Example 5: Example checkpoint event

{
  "@context": "https://w3id.org/web-ledger/v1",
  "id": BLOCK_ID,
  "type": "LedgerCheckpointBlock",
  "checkpointLog": CHECKPOINT\_LOG\_URL,
  "checkpointLogHash": CHECKPOINT\_LOG\_HASH,
  "signature": \[ SIGNATURES \] }

A checkpoint event declares a `CHECKPOINT_LOG_URL` (e.g. `https://example.org/ledger-agents/example/checkpoints/132`) and a `CHECKPOINT_LOG_HASH` (e.g. `urn:sha256:7fa3b9eaa8d92d2b87abf83d88a92ff23`). All notaries typically download the checkpoint log and check it before providing signatures noting that the checkpoint log is valid. There is a detailed [example of a checkpoint event](#example-checkpoint-block) in the appendix.

Issue 2: Checkpointing feature is highly experimental

How checkpoints are generated are a current topic of debate. The configuration event doesn't specify how often checkpoints can/should happen. It is also debatable that a checkpoint should be included in a consensus event and shouldn't be a separate event.

