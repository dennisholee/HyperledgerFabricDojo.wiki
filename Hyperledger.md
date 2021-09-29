
* Node: Generic term for any type of application that is part of the Fabric network. A node in a Fabric network can be one of three things: Client, Peer or Ordering Service Node (Orderer)
* Peer: Every peer maintains a copy of the ledger. The peers execute a consensus protocol to validate transactions, group them into blocks, and build a hash chain over the blocks. A peer may be an endorser for a specific chaincode, but doesn't have to be.
  * Endorser: Part of every peer. Runs the chaincode and produces the RW sets.
  * Committer: Part of every peer. Performs validation of transactions after ordering
  * Ledger: Part of every peer. Stores blockchain state and history.
* Orderer: Separate instances responsible for reaching consensus on the order of transactions, i.e. Raft based
* Client: Submits transaction proposals to peers, specifically those peers that are endorsers for the relevant chaincode
* User: Has a valid user certificate issued by an MSP. Creates transactions using a client to interact with chaincode.

Src: https://stackoverflow.com/questions/60305387/difference-between-node-peer-and-user-in-hyperledger-fabric

* Peer use chaincode to access its copy of the distributed ledger.
* A peer can host multiple ledgers and chaincodes.
* Expect peer to host chaincode and its corresponding ledger however it is possible to host the ledger on its on.
* Applications always connect to peers to access chaincodes and their corresponding ledger.


Development Environment

```sh
curl https://raw.githubusercontent.com/hyperledger/fabric/v0.6/examples/docker-compose/single-peer-ca.yaml -o single-peer-ca.yaml 2>/dev/null

docker-compose -f single-peer-ca.yaml up
```

# Membership Service Provider (MSP)

Alternatively for test environment, the `cryptogen` tool can be used.

Generate a MSP Certificate `cryptogen generate --config crypto-config.yaml`