# Solidity API

## LockerToken

### migrator

```solidity
address migrator
```

### init

```solidity
function init(address _token, address _staking, address _migrator) external
```

### migrateTokenFor

```solidity
function migrateTokenFor(uint256 _value, uint256 _startDate, uint256 _endDate, address _who) external returns (uint256)
```

