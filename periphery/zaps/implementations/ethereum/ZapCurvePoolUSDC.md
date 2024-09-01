# Solidity API

## ZapCurvePoolUSDC

### constructor

```solidity
constructor(address _staking, address _psm) public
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

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

