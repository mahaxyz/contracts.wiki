# Solidity API

## BaseLocker

Votes have a weight depending on time, so that users are
committed to the future of (whatever they are voting for)

### WEEK

```solidity
uint256 WEEK
```

### MAXTIME

```solidity
uint256 MAXTIME
```

### MULTIPLIER

```solidity
uint256 MULTIPLIER
```

### supply

```solidity
uint256 supply
```

### version

```solidity
string version
```

### decimals

```solidity
uint8 decimals
```

### tokenId

```solidity
uint256 tokenId
```

_Current count of token_

### staking

```solidity
contract IOmnichainStaking staking
```

### _underlying

```solidity
contract IERC20 _underlying
```

### _locked

```solidity
mapping(uint256 => struct ILocker.LockedBalance) _locked
```

### __BaseLocker_init

```solidity
function __BaseLocker_init(string _name, string _symbol, address _token, address _staking, uint256 _maxTime) internal
```

### supportsInterface

```solidity
function supportsInterface(bytes4 _interfaceID) public view returns (bool)
```

_Interface identification is specified in ERC-165._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _interfaceID | bytes4 | Id of the interface |

### lockedEnd

```solidity
function lockedEnd(uint256 _tokenId) external view returns (uint256)
```

Get timestamp when `_tokenId`'s lock finishes

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 | User NFT |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | Epoch time of the lock end |

### underlying

```solidity
function underlying() external view returns (contract IERC20)
```

Get the underlying ERC20 token

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | contract IERC20 | The ERC20 token contract |

### locked

```solidity
function locked(uint256 _tokenId) external view returns (struct ILocker.LockedBalance)
```

Get the locked balance details of an NFT

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 | The NFT ID |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | struct ILocker.LockedBalance | The LockedBalance struct containing lock details |

### votingPowerOf

```solidity
function votingPowerOf(address _owner) external view returns (uint256 _power)
```

_Returns the voting power of the `_owner`.
     Throws if `_owner` is the zero address. NFTs assigned to the zero address are considered invalid._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _owner | address | Address for whom to query the voting power of. |

### _calculatePower

```solidity
function _calculatePower(struct ILocker.LockedBalance lock) internal view returns (uint256 power)
```

### _depositFor

```solidity
function _depositFor(uint256 _tokenId, uint256 _value, uint256 _unlockTime, struct ILocker.LockedBalance _lock, enum ILocker.DepositType _type) internal virtual
```

Deposit and lock tokens for a user

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 | NFT that holds lock |
| _value | uint256 | Amount to deposit |
| _unlockTime | uint256 | New time when to unlock the tokens, or 0 if unchanged |
| _lock | struct ILocker.LockedBalance | Previous locked amount / timestamp |
| _type | enum ILocker.DepositType | The type of deposit |

### merge

```solidity
function merge(uint256 _from, uint256 _to) external
```

Merge two NFTs into one

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _from | uint256 | The ID of the NFT to merge from |
| _to | uint256 | The ID of the NFT to merge into |

### depositFor

```solidity
function depositFor(uint256 _tokenId, uint256 _value) external
```

Deposit `_value` tokens for `_tokenId` and add to the lock

_Anyone (even a smart contract) can deposit for someone else, but
     cannot extend their locktime and deposit for a brand new user_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 | lock NFT |
| _value | uint256 | Amount to add to user's lock |

### createLockFor

```solidity
function createLockFor(uint256 _value, uint256 _lockDuration, address _to, bool _stakeNFT) external returns (uint256)
```

Deposit `_value` tokens for `_to` and lock for `_lockDuration`

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _value | uint256 | Amount to deposit |
| _lockDuration | uint256 | Number of seconds to lock tokens for (rounded down to nearest week) |
| _to | address | Address to deposit |
| _stakeNFT | bool |  |

### createLock

```solidity
function createLock(uint256 _value, uint256 _lockDuration, bool _stakeNFT) external returns (uint256)
```

Deposit `_value` tokens for `msg.sender` and lock for `_lockDuration`

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _value | uint256 | Amount to deposit |
| _lockDuration | uint256 | Number of seconds to lock tokens for (rounded down to nearest week) |
| _stakeNFT | bool | Should we also stake the NFT as well? |

### increaseAmount

```solidity
function increaseAmount(uint256 _tokenId, uint256 _value) external
```

Deposit `_value` additional tokens for `_tokenId` without modifying the unlock time

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 |  |
| _value | uint256 | Amount of tokens to deposit and add to the lock |

### increaseUnlockTime

```solidity
function increaseUnlockTime(uint256 _tokenId, uint256 _lockDuration) external
```

Extend the unlock time for `_tokenId`

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 |  |
| _lockDuration | uint256 | New number of seconds until tokens unlock |

### withdraw

```solidity
function withdraw(uint256 _tokenId) public virtual
```

Withdraw all tokens for `_tokenId`

_Only possible if the lock has expired_

### withdraw

```solidity
function withdraw(uint256[] _tokenIds) external
```

Withdraw tokens from multiple NFTs

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenIds | uint256[] | An array of NFT IDs |

### withdraw

```solidity
function withdraw(address _user) external
```

Withdraw tokens for a specific user

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _user | address | The address of the user |

### _createLock

```solidity
function _createLock(uint256 _value, uint256 _lockDuration, address _to, bool _stakeNFT) internal returns (uint256)
```

Deposit `_value` tokens for `_to` and lock for `_lockDuration`

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _value | uint256 | Amount to deposit |
| _lockDuration | uint256 | Number of seconds to lock tokens for (rounded down to nearest week) |
| _to | address | Address to deposit |
| _stakeNFT | bool | should we stake into the staking contract |

### balanceOfNFT

```solidity
function balanceOfNFT(uint256 _tokenId) public view returns (uint256)
```

Get the balance associated with an NFT

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tokenId | uint256 | The NFT ID |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The balance of the NFT |

### tokenURI

```solidity
function tokenURI(uint256) public view virtual returns (string)
```

