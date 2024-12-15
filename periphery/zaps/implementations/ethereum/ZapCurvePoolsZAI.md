# Solidity API

## ZapCurvePoolsZAI

### odos

```solidity
address odos
```

### szai

```solidity
contract IERC4626 szai
```

### constructor

```solidity
constructor(address _staking, address _psm, address _szai, address _odos) public
```

### zapWithOdos

```solidity
function zapWithOdos(contract IERC20 swapAsset, uint256 swapAmount, uint256 minLpAmount, bytes odosCallData) external payable
```

### _addLiquidity

```solidity
function _addLiquidity(uint256 zaiAmt, uint256 collatAmt, uint256 minLp) internal virtual
```

