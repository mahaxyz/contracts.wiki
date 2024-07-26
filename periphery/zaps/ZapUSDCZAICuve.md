# Solidity API

## ZapUSDCZAICuve

_This contract allows users to perform a Zap operation by swapping usdc for zai tokens, adding liquidity to curve
LP, and staking LP
tokens._

### odos

```solidity
address odos
```

### staking

```solidity
contract IERC4626 staking
```

### zai

```solidity
contract IERC20 zai
```

### usdc

```solidity
contract IERC20 usdc
```

### lp

```solidity
contract IERC20 lp
```

### psm

```solidity
contract IPegStabilityModule psm
```

### OdosSwapFailed

```solidity
error OdosSwapFailed()
```

### USDCTransferFailed

```solidity
error USDCTransferFailed()
```

### ZaiTransferFailed

```solidity
error ZaiTransferFailed()
```

### constructor

```solidity
constructor(address _odos, address _staking, address _zai, address _usdc, address _lp, address _psm) public
```

_Initializes the contract with the required contracts_

### zapUsdcIntoLP

```solidity
function zapUsdcIntoLP(uint256 usdcAmount, bytes odosSwapData) external
```

### zapZaiUsdcIntoLP

```solidity
function zapZaiUsdcIntoLP(uint256 zaiAmount, uint256 usdcAmount, bytes odosSwapData) external
```

### sweep

```solidity
function sweep() public
```

