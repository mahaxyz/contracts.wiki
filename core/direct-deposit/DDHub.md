# Solidity API

## DDHub

This is the main contract responsible for managing pools.

_Has permissions to mint/burn ZAI_

### zai

```solidity
contract IZaiStablecoin zai
```

The ZAI stablecoin contract

### RISK_ROLE

```solidity
bytes32 RISK_ROLE
```

The risk manager role

### EXECUTOR_ROLE

```solidity
bytes32 EXECUTOR_ROLE
```

The executor role

### feeCollector

```solidity
address feeCollector
```

The fee collector address

### globalDebtCeiling

```solidity
uint256 globalDebtCeiling
```

The total debt ceiling for all pools

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |

### _poolInfos

```solidity
mapping(contract IDDPool => struct IDDHub.PoolInfo) _poolInfos
```

### initialize

```solidity
function initialize(address _feeCollector, uint256 _globalDebtCeiling, address _zai, address _governance) external
```

Initializes the contract

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _feeCollector | address | The address to send fees to |
| _globalDebtCeiling | uint256 | The global debt ceiling |
| _zai | address | The ZAI stablecoin contract |
| _governance | address | The governance contract for ownership |

### poolInfos

```solidity
function poolInfos(contract IDDPool pool) external view returns (struct IDDHub.PoolInfo info)
```

The pool info for a given pool

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to get the info for |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| info | struct IDDHub.PoolInfo | The pool info |

### isPool

```solidity
function isPool(address pool) external view returns (bool what)
```

Checks if a pool is registered

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | address | The pool to check |

### exec

```solidity
function exec(contract IDDPool pool) external
```

Executes the actions for a pool

_This is a permission-less function_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to execute actions for |

### registerPool

```solidity
function registerPool(contract IDDPool pool, contract IDDPlan plan, uint256 debtCeiling) external
```

Registers a pool

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to register |
| plan | contract IDDPlan | The plan to use for the pool |
| debtCeiling | uint256 | The debt ceiling for the pool |

### reduceDebtCeiling

```solidity
function reduceDebtCeiling(contract IDDPool pool, uint256 amountToReduce) external
```

Reduces the debt ceiling for a pool

_Callable by the risk manager only_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to reduce the debt ceiling for |
| amountToReduce | uint256 | The amount to reduce the debt ceiling by |

### setDebtCeiling

```solidity
function setDebtCeiling(contract IDDPool pool, uint256 amount) external
```

Sets the debt ceiling for a pool

_Callable by the governance only_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to set the debt ceiling for |
| amount | uint256 | The new debt ceiling |

### setFeeCollector

```solidity
function setFeeCollector(address who) external
```

Sets the fee collector

_Callable by governance only_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The new fee collector |

### setGlobalDebtCeiling

```solidity
function setGlobalDebtCeiling(uint256 amount) external
```

Sets the global debt ceiling

_Callable by governance only_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The new global debt ceiling |

### shutdownPool

```solidity
function shutdownPool(contract IDDPool pool) external
```

Shuts down a pool

_Callable by governance only_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to shutdown |

### evaluatePoolAction

```solidity
function evaluatePoolAction(contract IDDPool pool) public view returns (uint256 toWithdraw, uint256 toSupply)
```

Evaluates the actions to take for a pool

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to evaluate |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| toWithdraw | uint256 | The amount of ZAI to withdraw |
| toSupply | uint256 | The amount of ZAI to supply |

### _wipe

```solidity
function _wipe(contract IDDPool pool) internal
```

Unwinds a pool. Withdraws all ZAI (or max withdrawable ZAI) and burns it to the ground.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pool | contract IDDPool | The pool to unwind for |

### _sweepFees

```solidity
function _sweepFees(contract IDDPool pool) internal
```

### _exec

```solidity
function _exec(contract IDDPool pool, struct IDDHub.PoolInfo info) internal
```

### sweepFees

```solidity
function sweepFees(contract IDDPool pool) external
```

