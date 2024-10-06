# Solidity API

## OmnichainProposalSenderL1

Sends a proposal's data to remote chains for execution after the proposal passes on the main chain

_When used with GovernorBravo the owner of this contract must be set to the Timelock contract_

### lastStoredPayloadNonce

```solidity
uint64 lastStoredPayloadNonce
```

### storedExecutionHashes

```solidity
mapping(uint64 => bytes32) storedExecutionHashes
```

Execution hashes of failed messages

_[nonce] -> [executionHash]_

### lzEndpoint

```solidity
contract ILayerZeroEndpoint lzEndpoint
```

LayerZero endpoint for sending messages to remote chains

### trustedRemoteLookup

```solidity
mapping(uint16 => bytes) trustedRemoteLookup
```

Specifies the allowed path for sending messages (remote chainId => remote app address + local app address)

### SetTrustedRemoteAddress

```solidity
event SetTrustedRemoteAddress(uint16 remoteChainId, bytes remoteAddress)
```

Emitted when a remote message receiver is set for the remote chain

### ExecuteRemoteProposal

```solidity
event ExecuteRemoteProposal(uint16 remoteChainId, bytes payload)
```

Emitted when a proposal execution request sent to the remote chain

### ClearPayload

```solidity
event ClearPayload(uint64 nonce, bytes32 executionHash)
```

Emitted when a previously failed message successfully sent to the remote chain

### StorePayload

```solidity
event StorePayload(uint64 nonce, uint16 remoteChainId, bytes payload, bytes adapterParams, uint256 value, bytes reason)
```

Emitted when an execution hash of a failed message saved

### constructor

```solidity
constructor(contract ILayerZeroEndpoint _lzEndpoint, address _owner) public
```

### estimateFees

```solidity
function estimateFees(uint16 remoteChainId, bytes payload, bytes adapterParams) external view returns (uint256 nativeFee, uint256 zroFee)
```

Estimates LayerZero fees for cross-chain message delivery to the remote chain

_The estimated fees are the minimum required, it's recommended to increase the fees amount when sending a message. The unused amount will be refunded_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remoteChainId | uint16 | The LayerZero id of a remote chain |
| payload | bytes | The payload to be sent to the remote chain. It's computed as follows payload = abi.encode(targets, values, signatures, calldatas) |
| adapterParams | bytes | The params used to specify the custom amount of gas required for the execution on the destination |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| nativeFee | uint256 | The amount of fee in the native gas token (e.g. ETH) |
| zroFee | uint256 | The amount of fee in ZRO token |

### execute

```solidity
function execute(uint16 remoteChainId, bytes payload, bytes adapterParams) external payable
```

Sends a message to execute a remote proposal

_Stores the hash of the execution parameters if sending fails (e.g., due to insufficient fees)_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remoteChainId | uint16 | The LayerZero id of the remote chain |
| payload | bytes | The payload to be sent to the remote chain. It's computed as follows payload = abi.encode(targets, values, signatures, calldatas) |
| adapterParams | bytes | The params used to specify the custom amount of gas required for the execution on the destination |

### retryExecute

```solidity
function retryExecute(uint64 nonce, uint16 remoteChainId, bytes payload, bytes adapterParams, uint256 originalValue) external payable
```

Resends a previously failed message

_Allows to provide more fees if needed. The extra fees will be refunded to the caller_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| nonce | uint64 | The nonce to identify a failed message |
| remoteChainId | uint16 | The LayerZero id of the remote chain |
| payload | bytes | The payload to be sent to the remote chain. It's computed as follows payload = abi.encode(targets, values, signatures, calldatas) |
| adapterParams | bytes | The params used to specify the custom amount of gas required for the execution on the destination |
| originalValue | uint256 | The msg.value passed when execute() function was called |

### setTrustedRemoteAddress

```solidity
function setTrustedRemoteAddress(uint16 remoteChainId, bytes remoteAddress) external
```

Sets the remote message receiver address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remoteChainId | uint16 | The LayerZero id of a remote chain |
| remoteAddress | bytes | The address of the contract on the remote chain to receive messages sent by this contract |

### setConfig

```solidity
function setConfig(uint16 version, uint16 chainId, uint256 configType, bytes config) external
```

Sets the configuration of the LayerZero messaging library of the specified version

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | uint16 | Messaging library version |
| chainId | uint16 | The LayerZero chainId for the pending config change |
| configType | uint256 | The type of configuration. Every messaging library has its own convention |
| config | bytes | The configuration in bytes. It can encode arbitrary content |

### setSendVersion

```solidity
function setSendVersion(uint16 version) external
```

Sets the configuration of the LayerZero messaging library of the specified version

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | uint16 | New messaging library version |

### getConfig

```solidity
function getConfig(uint16 version, uint16 chainId, uint256 configType) external view returns (bytes)
```

Gets the configuration of the LayerZero messaging library of the specified version

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | uint16 | Messaging library version |
| chainId | uint16 | The LayerZero chainId |
| configType | uint256 | Type of configuration. Every messaging library has its own convention. |

