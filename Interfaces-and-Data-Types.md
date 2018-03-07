Here we will define the base interfaces and data types used in the Pocket Network Protocol. The following notation syntax belongs to the Solidity programming language.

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





