# Solidity API

## ZapAerodromePoolMAHA

### odos

```solidity
address odos
```

### maha

```solidity
contract IERC20 maha
```

### constructor

```solidity
constructor(address _staking, address _bridge, address _router, address _odos, address _maha) public
```

### zapWithOdos

```solidity
function zapWithOdos(contract IERC20 swapAsset, uint256 swapAmount, uint256 minLpAmount, bytes odosCallData) external payable
```

Zaps collateral into ZAI LP tokens with any token by using Odos

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| swapAsset | contract IERC20 | The asset to swap into USDC using Odos |
| swapAmount | uint256 | The amount of `swapAsset` to swap |
| minLpAmount | uint256 | The minimum LP tokens to receive after zapping |
| odosCallData | bytes | Encoded Odos swap data |

