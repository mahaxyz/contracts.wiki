# Solidity API

## DDOperatorPlan

An operator sets the desired target assets for a simple vault

### enabled

```solidity
uint256 enabled
```

### targetAssets

```solidity
uint256 targetAssets
```

### OPERATOR_ROLE

```solidity
bytes32 OPERATOR_ROLE
```

### constructor

```solidity
constructor(uint48 _initialDelay, address _governance, uint256 _targetAssets) public
```

### setTargetAssets

```solidity
function setTargetAssets(uint256 value) external
```

### getTargetAssets

```solidity
function getTargetAssets(uint256) external view returns (uint256)
```

Determines what the position should be based on current assets
and the custom plan rules.

_The `currentAssets` arguement is not used in this plan._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | uint256 |  |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 target assets the Hub should wind or unwind to in Dai |

### active

```solidity
function active() public view returns (bool)
```

Reports whether the plan is active

### disable

```solidity
function disable() external
```

Disables the plan so that it would instruct the Hub to unwind
its entire position.

_Implementation should be permissioned._

