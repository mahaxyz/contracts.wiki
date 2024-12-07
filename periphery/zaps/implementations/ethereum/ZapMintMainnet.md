# Solidity API

## ZapMintMainnet

### psm

```solidity
contract IPegStabilityModule psm
```

### odos

```solidity
address odos
```

### zai

```solidity
contract IERC20 zai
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
event Zapped(address user, address token, uint256 collateralAmount, uint256 zaiAmount, uint256 newStakedAmount)
```

### constructor

```solidity
constructor(address _psm, address _odos) public
```

### _sweep

```solidity
function _sweep(contract IERC20 token) internal
```

### zapWithOdos

```solidity
function zapWithOdos(contract IERC20 swapAsset, uint256 swapAmount, uint256 minAmount, bytes odosCallData) external payable
```

