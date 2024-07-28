# Solidity API

## ZapSafetyPool

_This contract allows users to directly stake into the safety pool_

### safetyPool

```solidity
contract IERC4626 safetyPool
```

The safety pool contract

### zai

```solidity
contract IERC20 zai
```

The ZAI stablecoin

### TokenTransferFailed

```solidity
error TokenTransferFailed()
```

### ZaiTransferFailed

```solidity
error ZaiTransferFailed()
```

### constructor

```solidity
constructor(address _safetyPool, address _zai) public
```

_Initializes the contract with the required contracts_

### zapIntoSafetyPool

```solidity
function zapIntoSafetyPool(contract IPegStabilityModule psm, contract IERC20 asset, uint256 amountIn) external
```

Allows a user to zap into the safety pool

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| psm | contract IPegStabilityModule | The Peg Stability Module |
| asset | contract IERC20 | The asset to zap |
| amountIn | uint256 | The amount to zap |

### sweep

```solidity
function sweep(contract IERC20 token) public
```

