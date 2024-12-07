# Solidity API

## IMahaLocker

### migrateTokenFor

```solidity
function migrateTokenFor(uint256 _value, uint256 _startDate, uint256 _endDate, address _who) external returns (uint256)
```

## MigrateTokenLocks

### merkleRoot

```solidity
bytes32 merkleRoot
```

### maha

```solidity
contract IERC20 maha
```

### locker

```solidity
contract IMahaLocker locker
```

### staker

```solidity
contract IOmnichainStaking staker
```

### isTokenIdMigrated

```solidity
mapping(uint256 => bool) isTokenIdMigrated
```

### isTokenIdBanned

```solidity
mapping(uint256 => bool) isTokenIdBanned
```

### isAddressBanned

```solidity
mapping(address => bool) isAddressBanned
```

### WEEK

```solidity
uint256 WEEK
```

### initialize

```solidity
function initialize(address _maha, address _locker, address _governance, bytes32 _merkleRoot) external
```

### migrateLock

```solidity
function migrateLock(uint256 _value, uint256 _startDate, uint256 _endDate, uint256 _tokenId, address _who, uint256 _mahaReward, bytes32[] _proof) external returns (uint256)
```

### migrateLockAndStakeBonus

```solidity
function migrateLockAndStakeBonus(uint256 _value, uint256 _startDate, uint256 _endDate, uint256 _tokenId, address _who, uint256 _mahaReward, bytes32[] _proof) external returns (uint256)
```

### migrateLocks

```solidity
function migrateLocks(uint256[] _value, uint256[] _startDate, uint256[] _endDate, uint256[] _tokenId, address[] _who, uint256[] _mahaReward, bytes32[][] proof) external
```

### isLockValid

```solidity
function isLockValid(uint256 _value, uint256 _startDate, uint256 _endDate, address _owner, uint256 _tokenId, uint256 _mahaReward, bytes32[] proof) public view returns (bool)
```

### refund

```solidity
function refund() external
```

### toggleBanID

```solidity
function toggleBanID(uint256 id) external
```

### togglePause

```solidity
function togglePause() external
```

### toggleBanOwner

```solidity
function toggleBanOwner(address _who) external
```

### _migrateLock

```solidity
function _migrateLock(uint256 _value, uint256 _startDate, uint256 _endDate, uint256 _tokenId, address _who, uint256 _mahaReward, bytes32[] proof, bool stakeBonus) internal returns (uint256)
```

