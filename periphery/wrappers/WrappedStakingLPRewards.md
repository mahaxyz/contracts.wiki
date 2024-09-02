# Solidity API

## WrappedStakingLPRewards

### vault

```solidity
address vault
```

### underlying

```solidity
contract IERC20 underlying
```

### rewardTokens

```solidity
contract IERC20[] rewardTokens
```

### initialize

```solidity
function initialize(string _name, string _symbol, address _vault, address[] _rewardTokens) external
```

### deposit

```solidity
function deposit(uint256 _amount, address _to) external
```

### withdraw

```solidity
function withdraw(uint256 _amount, address _to) external
```

