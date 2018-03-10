Here we will define the base interfaces and data types used in the Pocket Network Protocol. The following notation syntax belongs to the Solidity programming language.

# Data Types

**Relay**: It contains all information regarding each transaction relayed by `address sender;` and submitted by `address relayer;`. Both the sender and relayer sign the relay in the `bytes32 senderSignature;` and `bytes32 relayerSignature;`. `bytes32 txHash;` Is a hashed representation of the transaction relayed (the transaction format is to be determined, but it should include the token id as part of the header of the transaction). All verifications in the `mapping (address => bytes) verifications;` are signed by every one of the verifiers, hence the key `address`.

```
struct Relay {
    bytes32 txHash;
    address sender;
    bytes32 senderSignature;
    address relayer;
    bytes32 relayerSignature;
    bytes32 nodeNonce;
    mapping (address => bytes32) verifications;
}
```

**Epoch**: This is a timeframe within the network where multiple `mapping (uint256 => Relay[]) relays;` executed by a `Node` happened, accompanied by a `uint256[] relaysIndex;` which allows traversal over the `mapping (uint256 => Relay[]) relays;` easily. Each **Epoch** is delimited by it's `uint blockStart;` and `uint blockEnd;` which are the block numbers at which it started and ended. In addition we have the `mapping (address => uint256[]) relaysPerNode;` and `mapping (address => uint256[]) relaysPerSender;` which are used for reward calculation at the end of each `Epoch` and can be traversed using the `address[] relaysPerNodeIndex;` and `address[] relaysPerSenderIndex;`.

```
struct Epoch {
    uint256 blockStart;
    uint256 blockEnd;
    uint256 relayReward;
    mapping (uint256 => Relay[]) relays;
    uint256[] relaysIndex;
    mapping (address => uint256[]) relaysPerNode;
    address[] relaysPerNodeIndex;
    mapping (address => uint256[]) relaysPerSender;
    address[] relaysPerSenderIndex;
}
```

**Node**: Entity which performs or verifies every `Relay` operation, and expects a monetary reward from the aforementioned work in POKT. Each **Node** has a `address owner;`, a list of `bytes8[] networks;`, and the `bytes32 endpoint;` information encoded using the [Multiaddr Format](https://multiformats.io/multiaddr/).

```
struct Node {
    address owner;
    bytes8[] networks;
    bytes32 endpoint;
}
```

**Stake**: Every account in the network is going to be able to keep a single Stake, which indicates `uint256 epochIndex;` and the staked `uint256 amount;`. Also the `Stake` keeps track of the `uint256 relayCount;` which gets reset to 0 every time the account stakes POKT into the system.

```
struct Stake {
    uint256 epochIndex;
    uint256 relayCount;
    uint256 amount;
}
```

# Interfaces

**NodeRegistry**: Records the unique list of `Nodes` in the network. The `NodeRegistry` keeps a public mapping of `mapping (bytes32 => Node) public nodes;` where the key is a unique `bytes32 nonce;` which is a hash of the owner, networks and endpoint values. Also the `NodeRegistry` exposes a `bytes32[] public nodesIndex;` which helps find the `Node` in the mapping easily. In regard to functions, we have the `function registerNode(bytes8[] _networks, bytes32 _endpoint) public returns(bool) {}` which allows to register a new Node, if it doesn't exist already, returning a `bool` value indicating whether or not the registration was successful.

```
contract NodeRegistry {
    // State
    mapping (bytes32 => Node) public nodes;
    bytes32[] public nodesIndex;
    
    // Functions
    function registerNode(bytes8[] _networks, bytes32 _endpoint) public returns(bool) {}
}
```

**EpochRegistry**: Records the list of `Epochs` recorded in the network, each `Epoch` can contain 0-N `Relays`. 

```
contract EpochRegistry {
    // State
    mapping (uint256 => Epoch) public epochs;
    uint256[] public epochsIndex;
    uint256 public currentEpoch;
    uint256 public BLOCKS_PER_EPOCH;

    // Functions
    function EpochRegistry() {}
    function registerEpoch(uint256 _blockStart, uint256 _blockEnd) private returns(bool) {}
    function addRelayToCurrentEpoch(bytes32 _txHash, address _sender, bytes32 _senderSignature, address _relayer, bytes32 _relayerSignature, bytes32 _nodeNonce) public returns(bool) {}
    function permittedRelaysInCurrentEpoch(address _sender) public returns(uint256) {}
}
```

**Pocket**: POKT Token interface, with native Staking and Minting mechanisms.


