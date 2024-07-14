# Solidity API

## DDHub

This is the main contract responsible for managing pools.

_Has permissions to mint/burn ZAI_

### zai

```solidity
contract IZaiStablecoin zai
```

### RISK_ROLE

```solidity
bytes32 RISK_ROLE
```

### EXECUTOR_ROLE

```solidity
bytes32 EXECUTOR_ROLE
```

### feeCollector

```solidity
address feeCollector
```

### globalDebtCeiling

```solidity
uint256 globalDebtCeiling
```

### _poolInfos

```solidity
mapping(contract IDDPool => struct IDDHub.PoolInfo) _poolInfos
```

### initialize

```solidity
function initialize(address _feeCollector, uint256 _globalDebtCeiling, address _zai, address _governance) external
```

### poolInfos

```solidity
function poolInfos(contract IDDPool pool) external view returns (struct IDDHub.PoolInfo info)
```

### exec

```solidity
function exec(contract IDDPool pool) external
```

### registerPool

```solidity
function registerPool(contract IDDPool pool, contract IDDPlan plan, uint256 debtCeiling) external
```

### reduceDebtCeiling

```solidity
function reduceDebtCeiling(contract IDDPool pool, uint256 amountToReduce) external
```

### setDebtCeiling

```solidity
function setDebtCeiling(contract IDDPool pool, uint256 amount) external
```

### setFeeCollector

```solidity
function setFeeCollector(address who) external
```

### setGlobalDebtCeiling

```solidity
function setGlobalDebtCeiling(uint256 amount) external
```

### shutdownPool

```solidity
function shutdownPool(contract IDDPool pool) external
```

### evaluatePoolAction

```solidity
function evaluatePoolAction(contract IDDPool pool) public view returns (uint256 toSupply, uint256 toWithdraw)
```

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

