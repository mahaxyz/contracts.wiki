# Solidity API

## SafetyPool

Used to pay off any bad debt that may occur in the protocol

_https://docs.maha.xyz/mechanics/safety-pool_

### MANAGER_ROLE

```solidity
bytes32 MANAGER_ROLE
```

### withdrawalDelay

```solidity
uint256 withdrawalDelay
```

### withdrawalTimestamp

```solidity
mapping(address => uint256) withdrawalTimestamp
```

### withdrawalAmount

```solidity
mapping(address => uint256) withdrawalAmount
```

### initialize

```solidity
function initialize(string _name, string _symbol, address _stablecoin, uint256 _withdrawalDelay, address _governance, address _rewardToken1, address _rewardToken2, uint256 _rewardsDuration, address _stakingBoost) external
```

### queueWithdrawal

```solidity
function queueWithdrawal(uint256 shares) external
```

### cancelWithdrawal

```solidity
function cancelWithdrawal() external
```

### coverBadDebt

```solidity
function coverBadDebt(uint256 amount) external
```

### _withdraw

```solidity
function _withdraw(address caller, address receiver, address owner, uint256 assets, uint256 shares) internal
```

_Withdraw/redeem common workflow._

### _calculateBoostedBalance

```solidity
function _calculateBoostedBalance(address account) internal view returns (uint256 boostedBalance_, uint256 boostedTotalSupply_)
```

_Override the _calculateBoostedBalance function to account for the withdrawal queue_

