# Solidity API

## OmnichainGovernanceExecutorL2

Executes the proposal transactions sent from the main chain

_The owner of this contract controls LayerZero configuration. When used in production the owner should be set to a Timelock or this contract itself
This implementation is non-blocking meaning the failed messages will not block the future messages from the source. For the blocking behavior derive the contract from LzApp_

### ProposalExecuted

```solidity
event ProposalExecuted(bytes payload)
```

### ProposalFailed

```solidity
event ProposalFailed(uint16 _srcChainId, bytes _srcAddress, uint64 _nonce, bytes _reason)
```

### constructor

```solidity
constructor(address _endpoint, address _owner) public
```

### _blockingLzReceive

```solidity
function _blockingLzReceive(uint16 _srcChainId, bytes _srcAddress, uint64 _nonce, bytes _payload) internal virtual
```

### _nonblockingLzReceive

```solidity
function _nonblockingLzReceive(uint16, bytes, uint64, bytes _payload) internal virtual
```

Executes the proposal

_Called by LayerZero Endpoint when a message from the source is received_

### receive

```solidity
receive() external payable
```

