# Solidity API

## LockerToken

### initialize

```solidity
function initialize(address _token, address _staking) external
```

### updateLockStartDate

```solidity
function updateLockStartDate(uint256 _id, uint256 _startDate) external
```

Update the start date of a lock

_This function can only be called by the staking contract_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _id | uint256 | The lock id |
| _startDate | uint256 | The new start date |

