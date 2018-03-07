Here we will define the base interfaces and data types used in the Pocket Network Protocol. The following notation syntax belongs to the Solidity programming language.

Relay:

```
struct Relay {
    uint epoch;
    bytes32 txHash;
    bytes32 txTokenIdHash;
    address sender;
    address relayer;
    address[] verifiers;
    mapping (address => bytes32) verifications;
}
```





