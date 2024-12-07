# Solidity API

## ZapCurvePoolUSDC

### usdc

```solidity
contract IERC20 usdc
```

### odos

```solidity
address odos
```

### constructor

```solidity
constructor(address _staking, address _psm, address _usdc, address _odos) public
```

### zapWithOdos

```solidity
function zapWithOdos(contract IERC20 swapAsset, uint256 swapAmount, uint256 minLpAmount, bytes odosCallData) external payable
```

Zaps collateral into ZAI LP tokens

_This function is used when the user only has collateral tokens._

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

