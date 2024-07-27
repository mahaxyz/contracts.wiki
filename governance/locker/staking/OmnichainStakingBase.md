# Solidity API

## OmnichainStakingBase

_An omnichain staking contract that allows users to stake their veNFT
and get some voting power. Once staked, the voting power is available cross-chain._

### locker

```solidity
contract ILocker locker
```

### __

```solidity
contract ILocker __
```

### poolVoter

```solidity
contract IPoolVoter poolVoter
```

### rewardsToken

```solidity
contract IERC20 rewardsToken
```

### periodFinish

```solidity
uint256 periodFinish
```

### rewardRate

```solidity
uint256 rewardRate
```

### rewardsDuration

```solidity
uint256 rewardsDuration
```

### lastUpdateTime

```solidity
uint256 lastUpdateTime
```

### rewardPerTokenStored

```solidity
uint256 rewardPerTokenStored
```

### lpPower

```solidity
mapping(uint256 => uint256) lpPower
```

### tokenPower

```solidity
mapping(uint256 => uint256) tokenPower
```

### lockedByToken

```solidity
mapping(uint256 => address) lockedByToken
```

### lockedTokenIdNfts

```solidity
mapping(address => uint256[]) lockedTokenIdNfts
```

### userRewardPerTokenPaid

```solidity
mapping(address => uint256) userRewardPerTokenPaid
```

### rewards

```solidity
mapping(address => uint256) rewards
```

### distributor

```solidity
address distributor
```

Account that distributes staking rewards

### __OmnichainStakingBase_init

```solidity
function __OmnichainStakingBase_init(string name, string symbol, address _locker, address _zeroToken, address _poolVoter, uint256 _rewardsDuration, address _distributor) internal
```

_Initializes the contract with the provided token lockers._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string |  |
| symbol | string |  |
| _locker | address | The address of the token locker contract. |
| _zeroToken | address |  |
| _poolVoter | address |  |
| _rewardsDuration | uint256 |  |
| _distributor | address |  |

### _onERC721ReceivedInternal

```solidity
function _onERC721ReceivedInternal(address, address from, uint256 tokenId, bytes data) internal returns (bytes4)
```

_Receives an ERC721 token from the lockers and grants voting power accordingly._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | address |  |
| from | address | The address sending the ERC721 token. |
| tokenId | uint256 | The ID of the ERC721 token. |
| data | bytes | Additional data. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | bytes4 | ERC721 onERC721Received selector. |

### getLockedNftDetails

```solidity
function getLockedNftDetails(address _user) external view returns (uint256[], struct ILocker.LockedBalance[])
```

_Gets the details of locked NFTs for a given user._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _user | address | The address of the user. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256[] | lockedTokenIds The array of locked NFT IDs. |
| [1] | struct ILocker.LockedBalance[] | tokenDetails The array of locked NFT details. |

### onERC721Received

```solidity
function onERC721Received(address to, address from, uint256 tokenId, bytes data) external returns (bytes4)
```

### unstakeToken

```solidity
function unstakeToken(uint256 tokenId) external
```

_Unstakes a regular token NFT and transfers it back to the user._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the regular token NFT to unstake. |

### increaseLockDuration

```solidity
function increaseLockDuration(uint256 tokenId, uint256 newLockDuration) external
```

_Updates the lock duration for a specific NFT._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the NFT for which to update the lock duration. |
| newLockDuration | uint256 | The new lock duration in seconds. |

### increaseLockAmount

```solidity
function increaseLockAmount(uint256 tokenId, uint256 newLockAmount) external
```

_Updates the lock amount for a specific NFT._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the NFT for which to update the lock amount. |
| newLockAmount | uint256 | The new lock amount in tokens. |

### updateRewardFor

```solidity
function updateRewardFor(address account) public
```

_Updates the reward for a given account._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | The address of the account. |

### getTokenPower

```solidity
function getTokenPower(uint256 amount) external view returns (uint256 power)
```

Returns how much max voting power this locker will give out for the
given amount of tokens. This varies for the instance of locker.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The amount of tokens to give voting power for. |

### earned

```solidity
function earned(address account) public view returns (uint256)
```

_Calculates the amount of rewards earned by an account._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | The address of the account. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The amount of rewards earned. |

### lastTimeRewardApplicable

```solidity
function lastTimeRewardApplicable() public view returns (uint256)
```

_Calculates the last time rewards were applicable._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The last time rewards were applicable. |

### totalNFTStaked

```solidity
function totalNFTStaked(address who) public view returns (uint256)
```

### rewardPerToken

```solidity
function rewardPerToken() public view returns (uint256)
```

_Calculates the reward per token._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The reward per token. |

### notifyRewardAmount

```solidity
function notifyRewardAmount(uint256 reward) external
```

### recoverERC20

```solidity
function recoverERC20(address tokenAddress, uint256 tokenAmount) external
```

### setPoolVoter

```solidity
function setPoolVoter(address what) external
```

Admin only function to set the pool voter contract

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| what | address | The new address for the pool voter contract |

### setRewardDistributor

```solidity
function setRewardDistributor(address what) external
```

Admin only function to set the rewards distributor

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| what | address | The new address for the rewards distributor |

### initDelegates

```solidity
function initDelegates(address[] who) external
```

Temporary fix to init the delegate variable for a given user. This is
an admin only function as it's a temporary fix. This can be permissionless.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address[] | The who for whom delegate should be called. |

### getReward

```solidity
function getReward() public
```

_Transfers rewards to the caller._

### getRewardETH

```solidity
function getRewardETH() public
```

_This is an ETH variant of the get rewards function. It unwraps the token and sends out
raw ETH to the user._

### transfer

```solidity
function transfer(address, uint256) public pure returns (bool)
```

_Prevents transfers of voting power._

### transferFrom

```solidity
function transferFrom(address, address, uint256) public pure returns (bool)
```

_Prevents transfers of voting power._

### deleteAnElement

```solidity
function deleteAnElement(uint256[] elements, uint256 element) internal pure returns (uint256[])
```

_Deletes an element from an array._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| elements | uint256[] | The array to delete from. |
| element | uint256 | The element to delete. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256[] | The updated array. |

### updateReward

```solidity
modifier updateReward(address account)
```

_Modifier to update the reward for a given account._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | The address of the account. |

### _getTokenPower

```solidity
function _getTokenPower(uint256 amount) internal view virtual returns (uint256 power)
```

### totalVotes

```solidity
function totalVotes() external view returns (uint256 power)
```

