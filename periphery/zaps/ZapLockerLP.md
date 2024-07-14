# Solidity API

## ZapLockerLP

_This contract allows users to perform a Zap operation by swapping ETH for Zero tokens, adding liquidity to Nile LP, and locking LP tokens._

### odos

```solidity
address odos
```

### locker

```solidity
contract ILocker locker
```

### zero

```solidity
contract IERC20 zero
```

### weth

```solidity
contract IWETH weth
```

### lp

```solidity
contract IERC20 lp
```

### OdosSwapFailed

```solidity
error OdosSwapFailed()
```

### EthSendFailed

```solidity
error EthSendFailed()
```

### ZeroTransferFailed

```solidity
error ZeroTransferFailed()
```

### constructor

```solidity
constructor(address _odos, address _locker, address _zero, address _weth) public
```

_Initializes the contract with required parameters._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _odos | address | The address of the Odos Router contract. |
| _locker | address | The address of the LP Token Locker contract. |
| _zero | address | The address of the Zero Token contract. |
| _weth | address | The address of WETH. |

### zapAndStake

```solidity
function zapAndStake(uint256 duration, uint256 zeroAmount, uint256 wethAmount, bytes odosSwapData) external payable
```

_Executes the Zap operation by swapping ETH for Zero tokens, adding liquidity to Nile LP, and locking LP tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| duration | uint256 | The duration for which the LP tokens will be locked. |
| zeroAmount | uint256 | How much ZERO the user will pass into the LP token |
| wethAmount | uint256 | How much WETH the user will pass into the LP token |
| odosSwapData | bytes | The data required for the Odos swap. |

### sweep

```solidity
function sweep() public
```

