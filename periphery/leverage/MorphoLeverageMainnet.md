# Solidity API

## MorphoLeverageMainnet

Leverages contract on Morpho

### MORPHO

```solidity
contract IMorpho MORPHO
```

### marketId

```solidity
IMorphoBase.Id marketId
```

### marketParams

```solidity
struct IMorphoBase.MarketParams marketParams
```

### constructor

```solidity
constructor(address _morpho, struct IMorphoBase.MarketParams _marketParams, address _wnative) internal
```

### _increasePos

```solidity
function _increasePos(struct ILoopingStrategy.IncreasePosParams params) internal
```

### _decreasePos

```solidity
function _decreasePos(struct ILoopingStrategy.DecreasePosParams params) internal returns (uint256 amtOut)
```

### _repayDebtWithCollateral

```solidity
function _repayDebtWithCollateral(struct ILoopingStrategy.RepayDebtWithCollateralParams params) internal
```

### _flashLoan

```solidity
function _flashLoan(address flashLoanToken, uint256 flashLoanAmt, bytes inputParams, enum ILoopingStrategy.OPERATION operation) internal
```

### onMorphoFlashLoan

```solidity
function onMorphoFlashLoan(uint256 assets, bytes params) external
```

### _executeOperationIncreasePos

```solidity
function _executeOperationIncreasePos(struct ILoopingStrategy.FlashLoanParams params) internal
```

### _executeOperationDecreasePos

```solidity
function _executeOperationDecreasePos(address flashLoanAsset, uint256 flashLoanAmt, struct ILoopingStrategy.FlashLoanParams params) internal
```

### _executeOperationRepayDebtWithCollateral

```solidity
function _executeOperationRepayDebtWithCollateral(address flashLoanAsset, uint256 flashLoanAmt, struct ILoopingStrategy.FlashLoanParams params) internal
```

### _reducePos

```solidity
function _reducePos(address collPool, uint256 collAmt, address borrToken, uint256 repayAmt, address onBehalfOf) internal returns (uint256)
```

_repay debt and withdraw collateral_

