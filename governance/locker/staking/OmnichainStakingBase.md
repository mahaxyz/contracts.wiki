# Solidity API

## OmnichainStakingBase

_An omnichain staking contract that allows users to stake their veNFT
and get some voting power. Once staked, the voting power is available cross-chain._

### locker

```solidity
contract ILocker locker
```

The address of the locker contract.

### rewards

```solidity
mapping(contract IERC20 => mapping(address => uint256)) rewards
```

Stores for each account the accumulated rewards

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### userRewardPerTokenPaid

```solidity
mapping(contract IERC20 => mapping(address => uint256)) userRewardPerTokenPaid
```

Stores for each account the `rewardPerToken`: we do the difference
between the current and the old value to compute what has been earned by an account

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### lastUpdateTime

```solidity
mapping(contract IERC20 => uint256) lastUpdateTime
```

Last time `rewardPerTokenStored` was updated

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### periodFinish

```solidity
mapping(contract IERC20 => uint256) periodFinish
```

Gets the period finish for a reward token

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### rewardPerTokenStored

```solidity
mapping(contract IERC20 => uint256) rewardPerTokenStored
```

Helps to compute the amount earned by someone.
Cumulates rewards accumulated for one token since the beginning.
Stored as a uint so it is actually a float times the base of the reward token

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### rewardRate

```solidity
mapping(contract IERC20 => uint256) rewardRate
```

Reward per second given to the staking contract, split among the staked tokens

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### rewardsDuration

```solidity
uint256 rewardsDuration
```

Duration of the reward distribution

### rewardTokens

```solidity
contract IERC20[] rewardTokens
```

The reward tokens for the staking contract

### weth

```solidity
contract IERC20 weth
```

The address of the WETH token.

### power

```solidity
mapping(uint256 => uint256) power
```

How much voting power a given NFT ID has.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### lockedByToken

```solidity
mapping(uint256 => address) lockedByToken
```

used to keep track of ownership of token lockers

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |

### lockedTokenIdNfts

```solidity
mapping(address => uint256[]) lockedTokenIdNfts
```

### distributor

```solidity
address distributor
```

The address of the rewards distributor.

### __OmnichainStakingBase_init

```solidity
function __OmnichainStakingBase_init(string name, string symbol, address _locker, address _weth, address[] _rewardTokens, uint256 _rewardsDuration, address _distributor) internal
```

_Initializes the contract with the provided token lockers._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string |  |
| symbol | string |  |
| _locker | address | The address of the token locker contract. |
| _weth | address |  |
| _rewardTokens | address[] |  |
| _rewardsDuration | uint256 |  |
| _distributor | address |  |

### rewardToken1

```solidity
function rewardToken1() public view returns (contract IERC20)
```

Gets the first reward token for which the rewards are distributed

### rewardToken2

```solidity
function rewardToken2() public view returns (contract IERC20)
```

Gets the second reward token for which the rewards are distributed

### registerNewRewardToken

```solidity
function registerNewRewardToken(contract IERC20 token) external
```

### totalVotes

```solidity
function totalVotes() external view returns (uint256)
```

The total number of votes in this contract

### getLockedNftDetails

```solidity
function getLockedNftDetails(address _user) external view returns (uint256[], struct ILocker.LockedBalance[])
```

Gets the details of locked NFTs for a given user.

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

Receives an ERC721 token from the lockers and grants voting power accordingly.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| to | address |  |
| from | address | The address sending the ERC721 token. |
| tokenId | uint256 | The ID of the ERC721 token. |
| data | bytes | Additional data. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | bytes4 | ERC721 onERC721Received selector. |

### unstakeToken

```solidity
function unstakeToken(uint256 tokenId) external
```

Unstakes a regular token NFT and transfers it back to the user.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the regular token NFT to unstake. |

### increaseLockDuration

```solidity
function increaseLockDuration(uint256 tokenId, uint256 newLockDuration) external
```

Updates the lock duration for a specific NFT.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the NFT for which to update the lock duration. |
| newLockDuration | uint256 | The new lock duration in seconds. |

### increaseLockAmount

```solidity
function increaseLockAmount(uint256 tokenId, uint256 newLockAmount) external
```

Updates the lock amount for a specific NFT.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenId | uint256 | The ID of the NFT for which to update the lock amount. |
| newLockAmount | uint256 | The new lock amount in tokens. |

### getTokenPower

```solidity
function getTokenPower(uint256 amount) external view returns (uint256 _power)
```

Returns how much max voting power this locker will give out for the
given amount of tokens. This varies for the instance of locker.

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The amount of tokens to give voting power for. |

### earned

```solidity
function earned(contract IERC20 token, address account) public view returns (uint256)
```

Returns how much a given account earned rewards

_It adds to the rewards the amount of reward earned since last time that is the difference
in reward per token from now and last time multiplied by the number of tokens staked by the person_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the rewards are earned |
| account | address | The account for which the rewards are earned |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | How much a given account earned rewards |

### lastTimeRewardApplicable

```solidity
function lastTimeRewardApplicable(contract IERC20 token) public view returns (uint256)
```

Queries the last timestamp at which a reward was distributed

_Returns the current timestamp if a reward is being distributed and the end of the staking
period if staking is done_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the last time reward applicable is requested |

### totalNFTStaked

```solidity
function totalNFTStaked(address who) public view returns (uint256)
```

The total number of NFTs staked in this contract for a user

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The address of the user. |

### rewardPerToken

```solidity
function rewardPerToken(contract IERC20 token) external view returns (uint256)
```

Used to actualize the `rewardPerTokenStored`

_It adds to the reward per token: the time elapsed since the `rewardPerTokenStored` was
last updated multiplied by the `rewardRate` divided by the number of tokens_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the reward per token is updated |

### notifyRewardAmount

```solidity
function notifyRewardAmount(contract IERC20 token, uint256 reward) external
```

Adds rewards to be distributed

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the rewards are added |
| reward | uint256 | Amount of reward tokens to distribute |

### recoverERC20

```solidity
function recoverERC20(address tokenAddress, uint256 tokenAmount) external
```

_Admin function to recover ERC20 tokens sent to this contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenAddress | address | The address of the ERC20 token to recover. |
| tokenAmount | uint256 | The amount of tokens to recover. |

### setRewardDistributor

```solidity
function setRewardDistributor(address what) external
```

Admin only function to set the rewards distributor

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| what | address | The new address for the rewards distributor |

### getRewardDual

```solidity
function getRewardDual(address who) public
```

Triggers a payment of the rewards earned for both tokens

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The account for which the rewards are paid |

### getRewardAll

```solidity
function getRewardAll(address who) public
```

### getReward

```solidity
function getReward(address who, contract IERC20 token) public
```

Triggers a payment of the reward earned to the msg.sender

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The account for which the rewards are paid |
| token | contract IERC20 | The token for which the rewards are paid |

### updateRewards

```solidity
function updateRewards(contract IERC20 token, address who) external
```

Updates the rewards for an account

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the rewards are updated |
| who | address | The account for which the rewards are updated |

### getRewardETH

```solidity
function getRewardETH(address who) public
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

### _deleteAnElement

```solidity
function _deleteAnElement(uint256[] elements, uint256 element) internal pure returns (uint256[])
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

### _updateReward

```solidity
function _updateReward(contract IERC20 token, address account) internal
```

Called frequently to update the staking parameters associated to an address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 | The token for which the rewards are updated |
| account | address | The account for which the rewards are updated |

### _updateRewardsAll

```solidity
function _updateRewardsAll(address account) internal
```

Called frequently to update the staking parameters associated to an address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | The account for which the rewards are updated |

### _earned

```solidity
function _earned(contract IERC20 token_, address account_) internal view returns (uint256)
```

Computes the amount earned by an account

_Takes into account the boosted balance and the boosted total supply_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token_ | contract IERC20 | The token for which the rewards are computed |
| account_ | address | The account for which the rewards are computed |

### _updateVotingPower

```solidity
function _updateVotingPower(address who, uint256 tokenId) internal
```

Computes the amount of voting power for a given amount of tokens

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The account for which the voting power is computed |
| tokenId | uint256 | The token ID for which the voting power is computed |

### _rewardPerToken

```solidity
function _rewardPerToken(contract IERC20 _token) internal view returns (uint256)
```

### _getTokenPower

```solidity
function _getTokenPower(uint256 amount) internal view virtual returns (uint256 power)
```

