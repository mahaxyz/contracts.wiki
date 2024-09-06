# Solidity API

## BaseLeverage

### WNATIVE

```solidity
address WNATIVE
```

### constructor

```solidity
constructor(address _wnative) internal
```

### increasePos

```solidity
function increasePos(struct ILoopingStrategy.IncreasePosParams params) external
```

_flash loan to execute increase position size_

### increasePosNative

```solidity
function increasePosNative(struct ILoopingStrategy.IncreasePosParams params) external payable
```

_flash loan to execute increase position size with native token_

### decreasePos

```solidity
function decreasePos(struct ILoopingStrategy.DecreasePosParams params) external
```

_flash loan to execute decrease position size_

### decreasePosNative

```solidity
function decreasePosNative(struct ILoopingStrategy.DecreasePosParams params) external
```

_flash loan to execute decrease position size return native token_

### repayDebtWithCollateral

```solidity
function repayDebtWithCollateral(struct ILoopingStrategy.RepayDebtWithCollateralParams params) external
```

_flash loan to execute repay debt with collateral_

### _swapExactIn

```solidity
function _swapExactIn(address swapper, address from, address to, uint256 amtIn, uint256 minAmtOut, bytes data) internal
```

### _swapExactOut

```solidity
function _swapExactOut(address swapper, address from, address to, uint256 amtOut, uint256 maxAmtIn, bytes data) internal
```

### _ensureApprove

```solidity
function _ensureApprove(address _token, address _to, uint256 _amt) internal
```

### _increasePos

```solidity
function _increasePos(struct ILoopingStrategy.IncreasePosParams params) internal virtual
```

### _repayDebtWithCollateral

```solidity
function _repayDebtWithCollateral(struct ILoopingStrategy.RepayDebtWithCollateralParams params) internal virtual
```

### _decreasePos

```solidity
function _decreasePos(struct ILoopingStrategy.DecreasePosParams params) internal virtual returns (uint256 amtOut)
```

### _reducePos

```solidity
function _reducePos(address collPool, uint256 collAmt, address borrToken, uint256 repayAmt, address onBehalfOf) internal virtual returns (uint256)
```

### receive

```solidity
receive() external payable
```

