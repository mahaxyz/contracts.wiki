# Solidity API

## SafetyPool

Used to pay off any bad debt that may occur in the protocol and also accure rewards

_https://docs.maha.xyz/mechanics/safety-pool_

### MANAGER_ROLE

```solidity
bytes32 MANAGER_ROLE
```

### initialize

```solidity
function initialize(address _stablecoin, address _governance, address _rewardToken1, address _rewardToken2, uint256 _rewardsDuration, address _stakingBoost) external
```

### coverBadDebt

```solidity
function coverBadDebt(uint256 amount) external
```

### setStakingBoost

```solidity
function setStakingBoost(address _stakingBoost) external
```

### _calculateBoostedBalance

```solidity
function _calculateBoostedBalance(address account) internal view returns (uint256 boostedBalance_, uint256 boostedTotalSupply_)
```

_Override the _calculateBoostedBalance function to account for the withdrawal queue_

