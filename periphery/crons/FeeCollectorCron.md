# Solidity API

## FeeCollectorCron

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

### stakerMahaZai

```solidity
contract IRewardDistributor stakerMahaZai
```

### stakerUsdcZai

```solidity
contract IRewardDistributor stakerUsdcZai
```

### weth

```solidity
contract IWETH weth
```

### EthCollected

```solidity
event EthCollected(uint256 amount)
```

### EthDistributed

```solidity
event EthDistributed(address to, uint256 amount)
```

### init

```solidity
function init(address _weth, address _odos, address[] _tokens, address _gelatoooooo, address _stakerMahaZai, address _stakerUsdcZai, address _owner) public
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

