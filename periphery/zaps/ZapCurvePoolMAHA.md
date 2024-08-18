# Solidity API

## ZapCurvePoolMAHA

### maha

```solidity
contract IERC20Metadata maha
```

### odos

```solidity
address odos
```

### constructor

```solidity
constructor(address _staking, address _maha, address _psm, address _odos) public
```

### zapIntoLP

```solidity
function zapIntoLP(uint256 collateralAmount, uint256 minLpAmount) public
```

Zaps collateral into ZAI LP tokens

_This function is used when the user only has collateral tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collateralAmount | uint256 | The amount of collateral to zap |
| minLpAmount | uint256 | The minimum amount of LP tokens to stake |

### zapIntoLPWithOdos

```solidity
function zapIntoLPWithOdos(contract IERC20Metadata swapAsset, uint256 swapAmount, uint256 minLpAmount, bytes odosCallData) external payable
```

### _zapIntoLP

```solidity
function _zapIntoLP(uint256 collateralAmount, uint256 minLpAmount) internal
```

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

