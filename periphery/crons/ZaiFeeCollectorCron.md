# Solidity API

## ZaiFeeCollectorCron

### collector

```solidity
address collector
```

### gelatoooooo

```solidity
address gelatoooooo
```

### odos

```solidity
address odos
```

### tokens

```solidity
address[] tokens
```

### safetyPoolZai

```solidity
contract IMultiStakingRewardsERC4626 safetyPoolZai
```

### stakerMahaZai

```solidity
contract IMultiStakingRewardsERC4626 stakerMahaZai
```

### stakerUsdcZai

```solidity
contract IMultiStakingRewardsERC4626 stakerUsdcZai
```

### weth

```solidity
contract IWETH weth
```

### rewardToken

```solidity
contract IERC20 rewardToken
```

### treasury

```solidity
address treasury
```

### RevenueCollected

```solidity
event RevenueCollected(uint256 amount)
```

### EthCollected

```solidity
event EthCollected(uint256 amount)
```

### RevenueDistributed

```solidity
event RevenueDistributed(address to, uint256 amount)
```

### init

```solidity
function init(address _rewardToken, address _weth, address _odos, address[] _tokens, address _gelatoooooo, address _stakerMahaZai, address _stakerUsdcZai, address _safetyPoolZai, address _governance) public
```

### receive

```solidity
receive() external payable
```

### setOdos

```solidity
function setOdos(address _odos) public
```

### balances

```solidity
function balances() public view returns (uint256[], address[])
```

### setTokens

```solidity
function setTokens(address[] _tokens) public
```

### approve

```solidity
function approve() public
```

### swap

```solidity
function swap(bytes data) public
```

### refund

```solidity
function refund(contract IERC20 token) public
```

