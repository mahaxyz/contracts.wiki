# Solidity API

## sUSDeCollectorCron

A contract that manages revenue distribution through USDC transfers, using Stargate for cross-chain messaging
        and optionally performing swaps via the ODOS router.

_The contract is upgradeable and inherits `Ownable2StepUpgradeable`. It supports setting an ODOS router,
     defining sZAI and USDC tokens, and has functions for swapping and cross-chain revenue distribution._

### EXECUTOR_ROLE

```solidity
bytes32 EXECUTOR_ROLE
```

### ODOS

```solidity
address ODOS
```

### SZAI

```solidity
contract IERC4626 SZAI
```

### OFT_ADAPTER

```solidity
contract IOFT OFT_ADAPTER
```

### ZAI

```solidity
contract IERC20 ZAI
```

### SUSDE

```solidity
contract IERC20 SUSDE
```

### treasury

```solidity
address treasury
```

### remoteDestination

```solidity
address remoteDestination
```

### remoteEID

```solidity
uint32 remoteEID
```

### RevenueDistributed

```solidity
event RevenueDistributed(address receiver, uint256 amount)
```

### RevenueCollected

```solidity
event RevenueCollected(uint256 amount)
```

### constructor

```solidity
constructor(address _odos, address _sZAI, address _sUSDe, address _adapter) public
```

### execute

```solidity
function execute(bytes data) public payable
```

Executes a transaction on the ODOS router, distributing revenue to sZAI and MAHA stakers, and the treasury.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | bytes | The transaction data to be executed on the ODOS router. |

### setDestinationAddresses

```solidity
function setDestinationAddresses(address _treasury, address _remoteAddr, uint32 _dstEID) external
```

Sets the destination addresses for cross-chain transfers.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _treasury | address | The address of the treasury. |
| _remoteAddr | address | The address of the remote destination. |
| _dstEID | uint32 | The destination Endpoint ID from layerzero |

### refund

```solidity
function refund(contract IERC20 token) external
```

Refunds the specified token balance held by the contract to the caller.

_Only callable by owner of the contract_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The ERC20 token to be refunded. |

### _bridgeToBase

```solidity
function _bridgeToBase(uint256 _amount) internal
```

Bridges the specified amount of ZAI to the remote chain.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _amount | uint256 | The amount of ZAI to be bridged. |

### _addressToBytes32

```solidity
function _addressToBytes32(address _addr) internal pure returns (bytes32)
```

Converts an address to a bytes32 format.

_This is necessary for cross-chain transfers where addresses need to be converted to bytes32._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _addr | address | The address to convert. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | bytes32 | The converted bytes32 representation of the address. |

### _calculatePercentage

```solidity
function _calculatePercentage(uint256 amount, uint256 bps) internal pure returns (uint256)
```

Calculates a percentage of a given `amount` based on basis points (bps).

_The calculation uses basis points, where 10,000 bps = 100%.
     Reverts if `amount * bps` is less than 10,000 to prevent overflow issues._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The initial amount to calculate the percentage from. |
| bps | uint256 | The basis points (bps) representing the percentage (e.g., 5000 for 50%). |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The calculated percentage of `amount` based on `bps`. |

