Here we will define the base interfaces and data types used in the Pocket Network Protocol. The following notation syntax belongs to the Solidity programming language.

# Data Types

**Relay**: It contains all information regarding each transaction relayed by `address sender;` and submitted by `address relayer;`. Both the sender and relayer sign the relay in the `bytes senderSignature;` and `bytes relayerSignature;`. `bytes32 txHash;` Is a hashed representation of the transaction relayed (the transaction format is to be determined, but it should include the token id as part of the header of the transaction). All verifications in the `mapping (address => bytes) verifications;` are signed by every one of the verifiers, hence the key `address`.

```
struct Relay {
    bytes32 txHash;
    address sender;
    bytes32 senderSignature;
    address relayer;
    address relayerSignature;
    mapping (address => bytes32) verifications;
}
```

**Epoch**: This is a timeframe within the network where multiple `mapping (address => Relay[]) relays;` happened. Each epoch has a given `uint index;` which indicates the order in which it happened. Each **Epoch** is delimited by it's `uint blockStart;` and `uint blockEnd;` which are the block numbers at which it started and ended.

```
struct Epoch {
    uint256 index;
    uint256 blockStart;
    uint256 blockEnd;
    mapping (address => Relay[]) relays;
}
```

**Node**: Entity which performs every Relay operation, either creation of verification of, and expects a monetary reward from the aforementioned work in POKT. Each **Node** has a `address owner;`, a list of `bytes8[] networks;`, and the `bytes32 endpoint;` information encoded using the [Multiaddr Format](https://multiformats.io/multiaddr/).

```
struct Node {
    address owner;
    bytes8[] networks;
    bytes32 endpoint;
}
```

**Stake**: Every account in the network is going to be able to keep a single Stake, which indicates `uint256 epochIndex;` and the staked `uint256 amount;`.

```
struct Stake {
    uint256 epochIndex;
    uint256 amount;
}
```

# Interfaces

**NodeRegistry**: Records the unique list of `Nodes` in the network. The `NodeRegistry` keeps a public mapping of `mapping (bytes32 => Node) public nodes;` where the key is a unique `bytes32 nonce;` which is a hash of the owner, networks and endpoint values. Also the `NodeRegistry` exposes a `bytes32[] public nodesIndex;` which helps find the `Node` in the mapping easily. In regard to functions, we have the `function registerNode(bytes8[] networks, bytes32 endpoint) public returns(bool) {}` which allows to register a new Node, if it doesn't exist already, returning a `bool` value indicating whether or not the registration was successful. We also have access to the `function removeNode(bytes32 nonce) public returns(bool) {}` which removes a `Node` from the registry, which only the owner of the `Node` can access, it returns a `bool` value indicating whether or not the deletion of the `Node` was successful.

```
contract NodeRegistry {
    // State
    mapping (bytes32 => Node) public nodes;
    bytes32[] public nodesIndex;
    
    // Functions
    function registerNode(bytes8[] networks, bytes32 endpoint) public returns(bool) {}
    function removeNode(bytes32 nonce) public returns(bool) {}
}
```

**EpochRegistry**: Records the list of `Epochs` recorded in the network, each `Epoch` can contain 0-N `Relays`.

**Pocket**: POKT Token interface, with native Staking and Minting mechanisms.


