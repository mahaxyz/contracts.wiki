# Solidity API

## LockerToken

### initialize

```solidity
function initialize(address _token, address _staking) external
```

### updateLockDates

```solidity
function updateLockDates(uint256 _id, uint256 _startDate, uint256 _endDate) external
```

Update the start date of a lock

_This function can only be called by the staking contract_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _id | uint256 | The lock id |
| _startDate | uint256 | The new start date |
| _endDate | uint256 |  |

