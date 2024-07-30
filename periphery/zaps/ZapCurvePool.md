# Solidity API

## ICurveRouter

### add_liquidity

```solidity
function add_liquidity(address _pool, uint256[3] _deposit_amounts, uint256 _min_mint_amount) external returns (uint256)
```

## ZapCurvePool

_This contract allows users to perform a Zap operation by swapping collateral for zai tokens, adding liquidity to
curve LP, and staking the LP tokens._

### staking

```solidity
contract IERC4626 staking
```

### pool

```solidity
contract ICurveStableSwapNG pool
```

### router

```solidity
contract ICurveRouter router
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

### OdosSwapFailed

```solidity
error OdosSwapFailed()
```

### CollateralTransferFailed

```solidity
error CollateralTransferFailed()
```

### ZaiTransferFailed

```solidity
error ZaiTransferFailed()
```

### Zapped

```solidity
event Zapped(address user, uint256 collateralAmount, uint256 zaiAmount, uint256 newStakedAmount)
```

### constructor

```solidity
constructor(address _staking, address _psm, address _router) public
```

_Initializes the contract with the required contracts_

### zapIntoLP

```solidity
function zapIntoLP(uint256 collateralAmount, uint256 minLpAmount) external
```

Zaps collateral into ZAI LP tokens

_This function is used when the user only has collateral tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collateralAmount | uint256 | The amount of collateral to zap |
| minLpAmount | uint256 | The minimum amount of LP tokens to stake |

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

### sweep

```solidity
function sweep() public
```

