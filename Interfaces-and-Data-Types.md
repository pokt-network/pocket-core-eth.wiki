Here we will define the base interfaces and data types used in the Pocket Network Protocol. The following notation syntax belongs to the Solidity programming language.

# Data Types

**Relay**: It contains all information regarding each transaction relayed by `address sender;` and submitted by `address relayer;`. Both the sender and relayer sign the relay in the `bytes senderSignature;` and `bytes relayerSignature;`. `bytes32 txHash;` Is a hashed representation of the transaction relayed (the transaction format is to be determined, but it should include the token id as part of the header of the transaction). All verifications in the `mapping (address => bytes) verifications;` are signed by every one of the verifiers, hence the key `address`.

```
struct Relay {
    bytes txHash;
    address sender;
    bytes senderSignature;
    address relayer;
    bytes relayerSignature;
    mapping (address => bytes) verifications;
}
```

**Epoch**: This is a timeframe within the network where multiple `mapping (address => Relay[]) relays;` happened. Each epoch has a given `uint index;` which indicates the order in which it happened. Each **Epoch** is delimited by it's `uint blockStart;` and `uint blockEnd;` which are the block numbers at which it started and ended.

```
struct Epoch {
    uint index;
    uint blockStart;
    uint blockEnd;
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

# Interfaces



