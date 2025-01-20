# Solidity API

## ILockerWithUpdate

### updateLockDates

```solidity
function updateLockDates(uint256 _id, uint256 _startDate, uint256 _endDate) external
```

## OmnichainStakingToken

### migrator

```solidity
address migrator
```

### migratedLockId

```solidity
mapping(uint256 => bool) migratedLockId
```

### initialize

```solidity
function initialize(address _locker, address _weth, address[] _rewardTokens, uint256 _rewardsDuration, address _owner, address _distributor) external
```

### _getTokenPower

```solidity
function _getTokenPower(uint256 amount) internal pure returns (uint256 power)
```

### setMigrator

```solidity
function setMigrator(address _migrator) external
```

### migrate

```solidity
function migrate(uint256 id, uint256 _value, uint256 _startDate, uint256 _endDate, address _who) external
```

### moveLockOwnership

```solidity
function moveLockOwnership(uint256 _id, address _to) external
```

