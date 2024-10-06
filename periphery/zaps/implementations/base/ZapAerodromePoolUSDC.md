# Solidity API

## ZapAerodromePoolUSDC

### constructor

```solidity
constructor(address _staking, address _bridge, address _router) public
```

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

### _zapDepegged

```solidity
function _zapDepegged(uint256 collateralAmount, uint256 minLpAmount) internal
```

### _zapNormal

```solidity
function _zapNormal(uint256 collateralAmount, uint256 minLpAmount) internal
```

### zapOutOfLP

```solidity
function zapOutOfLP(uint256 amount, uint256 minCollateralAmount) external
```

