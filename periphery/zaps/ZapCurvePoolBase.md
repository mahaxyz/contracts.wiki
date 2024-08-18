# Solidity API

## ZapCurvePoolBase

_This contract allows users to perform a Zap operation by swapping collateral for zai tokens, adding liquidity to
curve LP, and staking the LP tokens._

### staking

```solidity
contract IERC4626 staking
```

### pool

```solidity
contract IERC20Metadata pool
```

### zai

```solidity
contract IERC20Metadata zai
```

### collateral

```solidity
contract IERC20Metadata collateral
```

### psm

```solidity
contract IPegStabilityModule psm
```

### decimalOffset

```solidity
uint256 decimalOffset
```

### me

```solidity
address me
```

### OdosSwapFailed

```solidity
error OdosSwapFailed()
```

### CollateralTransferFailed

```solidity
error CollateralTransferFailed()
```

### TokenTransferFailed

```solidity
error TokenTransferFailed()
```

### Zapped

```solidity
event Zapped(address user, uint256 collateralAmount, uint256 zaiAmount, uint256 newStakedAmount)
```

### constructor

```solidity
constructor(address _staking, address _psm) internal
```

_Initializes the contract with the required contracts_

### zapWithZaiIntoLP

```solidity
function zapWithZaiIntoLP(uint256 zaiAmount, uint256 collateralAmount, uint256 minLpAmount) external
```

Zaps ZAI and collateral into LP tokens

_This function is used when the user already has ZAI tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| zaiAmount | uint256 | The amount of ZAI to zap |
| collateralAmount | uint256 | The amount of collateral to zap |
| minLpAmount | uint256 | The minimum amount of LP tokens to stake |

### _sweep

```solidity
function _sweep(contract IERC20Metadata token) internal
```

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

