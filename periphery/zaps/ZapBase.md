# Solidity API

## ZapBase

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
constructor(address _staking) internal
```

_Initializes the contract with the required contracts_

### _sweep

```solidity
function _sweep(contract IERC20Metadata token) internal
```

