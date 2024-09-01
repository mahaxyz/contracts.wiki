# Solidity API

## MorphoLeverageBase

Leverages contract on Morpho

### MORPHO

```solidity
contract IMorpho MORPHO
```

### constructor

```solidity
constructor(address _morpho, address _wnative) internal
```

### _flashLoan

```solidity
function _flashLoan(address borrToken, uint256 borrAmt, bytes inputParams, enum ILoopingStrategy.OPERATION operation) internal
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

