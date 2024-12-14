# Solidity API

## ZapCurvePoolMAHA

### maha

```solidity
contract IERC20 maha
```

### odos

```solidity
address odos
```

### constructor

```solidity
constructor(address _staking, address _psm, contract IERC20 _maha, address _odos) public
```

### zapWithOdos

```solidity
function zapWithOdos(contract IERC20 swapAsset, uint256 swapAmount, uint256 minLpAmount, bytes odosCallData) external payable
```

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

