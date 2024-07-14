# Solidity API

## VestUiHelper

### omnichainStaking

```solidity
contract OmnichainStakingToken omnichainStaking
```

### omnichainStakingLp

```solidity
contract OmnichainStakingLP omnichainStakingLp
```

### LockedBalanceWithApr

```solidity
struct LockedBalanceWithApr {
  uint256 id;
  uint256 amount;
  uint256 end;
  uint256 start;
  uint256 power;
  uint256 apr;
}
```

### constructor

```solidity
constructor(address _omnichainStaking, address _omnichainStakingLp) public
```

### getLockDetails

```solidity
function getLockDetails(address _userAddress) external view returns (struct VestUiHelper.LockedBalanceWithApr[])
```

### getLPLockDetails

```solidity
function getLPLockDetails(address _userAddress) external view returns (struct VestUiHelper.LockedBalanceWithApr[])
```

### zeroToETH

```solidity
function zeroToETH() public pure returns (uint256)
```

