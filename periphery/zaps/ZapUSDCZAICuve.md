# Solidity API

## ZapUSDCZAICuve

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
constructor(address _staking, address _psm) public
```

_Initializes the contract with the required contracts_

### zapUsdcIntoLP

```solidity
function zapUsdcIntoLP(uint256 collateralAmount, uint256 minLpAmount) external
```

### zapZaiUsdcIntoLP

```solidity
function zapZaiUsdcIntoLP(uint256 zaiAmount, uint256 collateralAmount, uint256 minLpAmount) external
```

### sweep

```solidity
function sweep() public
```

