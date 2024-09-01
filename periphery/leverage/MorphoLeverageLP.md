# Solidity API

## IZapIntoLP

### zapIntoLP

```solidity
function zapIntoLP(uint256 collateralAmount, uint256 minLpAmount) external
```

### zapOutOfLP

```solidity
function zapOutOfLP(uint256 amount, uint256 minCollateralAmount) external
```

## MorphoLeverageLP

Leverages contract on Morpho with LP tokens

### MORPHO

```solidity
address MORPHO
```

### zap

```solidity
contract IZapIntoLP zap
```

### constructor

```solidity
constructor(address _morpho, address _wnative) internal
```

### _repayDebtWithCollateral

```solidity
function _repayDebtWithCollateral(struct ILoopingStrategy.RepayDebtWithCollateralParams params) internal
```

### _increasePos

```solidity
function _increasePos(struct ILoopingStrategy.IncreasePosParams params) internal
```

### _decreasePos

```solidity
function _decreasePos(struct ILoopingStrategy.DecreasePosParams params) internal returns (uint256 amtOut)
```

