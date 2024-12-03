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

### mahaBuyback

```solidity
address mahaBuyback
```

### mahaStakers

```solidity
address mahaStakers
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
constructor(address _odos, address _sZAI, address _sUSDe) public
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
function setDestinationAddresses(address _treasury, address _mahaStakers, address _mahaBuybacks) external
```

Sets the destination addresses for cross-chain transfers.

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

