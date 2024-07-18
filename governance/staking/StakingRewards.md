# Solidity API

## StakingRewards

The `StakingRewards` contracts allows to stake an ERC20 token to receive as reward another ERC20

_This contracts is managed by the reward distributor and implements the staking interface_

### onlyRewardsDistribution

```solidity
modifier onlyRewardsDistribution()
```

Checks to see if it is the `rewardsDistribution` calling this contract

_There is no Access Control here, because it can be handled cheaply through these modifiers_

### rewardToken

```solidity
contract IERC20 rewardToken
```

ERC20 token given as reward

### stakingToken

```solidity
contract IERC20 stakingToken
```

ERC20 token used for staking

### stakingBase

```solidity
uint256 stakingBase
```

Base of the staked token, it is going to be used in the case of sanTokens
which are not in base 10**18

### rewardsDistribution

```solidity
address rewardsDistribution
```

Rewards Distribution contract for this staking contract

### periodFinish

```solidity
uint256 periodFinish
```

Time at which distribution ends

### rewardRate

```solidity
uint256 rewardRate
```

Reward per second given to the staking contract, split among the staked tokens

### rewardsDuration

```solidity
uint256 rewardsDuration
```

Duration of the reward distribution

### lastUpdateTime

```solidity
uint256 lastUpdateTime
```

Last time `rewardPerTokenStored` was updated

### rewardPerTokenStored

```solidity
uint256 rewardPerTokenStored
```

Helps to compute the amount earned by someone
Cumulates rewards accumulated for one token since the beginning.
Stored as a uint so it is actually a float times the base of the reward token

### userRewardPerTokenPaid

```solidity
mapping(address => uint256) userRewardPerTokenPaid
```

Stores for each account the `rewardPerToken`: we do the difference
between the current and the old value to compute what has been earned by an account

### rewards

```solidity
mapping(address => uint256) rewards
```

Stores for each account the accumulated rewards

### constructor

```solidity
constructor(address _rewardsDistribution, address _rewardToken, address _stakingToken, uint256 _rewardsDuration) public
```

Initializes the staking contract with a first set of parameters

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _rewardsDistribution | address | Address owning the rewards token |
| _rewardToken | address | ERC20 token given as reward |
| _stakingToken | address | ERC20 token used for staking |
| _rewardsDuration | uint256 | Duration of the staking contract |

### zeroCheck

```solidity
modifier zeroCheck(address account)
```

Checks to see if the calling address is the zero address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | Address to check |

### updateReward

```solidity
modifier updateReward(address account)
```

Called frequently to update the staking parameters associated to an address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | Address of the account to update |

### totalSupply

```solidity
function totalSupply() external view returns (uint256)
```

Accesses the total supply

_Used instead of having a public variable to respect the ERC20 standard_

### balanceOf

```solidity
function balanceOf(address account) external view returns (uint256)
```

Accesses the number of token staked by an account

_Used instead of having a public variable to respect the ERC20 standard_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | Account to query the balance of |

### lastTimeRewardApplicable

```solidity
function lastTimeRewardApplicable() public view returns (uint256)
```

Queries the last timestamp at which a reward was distributed

_Returns the current timestamp if a reward is being distributed and the end of the staking
period if staking is done_

### rewardPerToken

```solidity
function rewardPerToken() public view returns (uint256)
```

Used to actualize the `rewardPerTokenStored`

_It adds to the reward per token: the time elapsed since the `rewardPerTokenStored` was
last updated multiplied by the `rewardRate` divided by the number of tokens_

### earned

```solidity
function earned(address account) public view returns (uint256)
```

Returns how much a given account earned rewards

_It adds to the rewards the amount of reward earned since last time that is the difference
in reward per token from now and last time multiplied by the number of tokens staked by the person_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| account | address | Address for which the request is made |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | How much a given account earned rewards |

### stake

```solidity
function stake(uint256 amount) external
```

Lets someone stake a given amount of `stakingTokens`

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | Amount of ERC20 staking token that the `msg.sender` wants to stake |

### withdraw

```solidity
function withdraw(uint256 amount) public
```

Lets a user withdraw a given amount of collateral from the staking contract

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | Amount of the ERC20 staking token that the `msg.sender` wants to withdraw |

### getReward

```solidity
function getReward() public
```

Triggers a payment of the reward earned to the msg.sender

### getRewardETH

```solidity
function getRewardETH() public
```

Triggers a payment of the reward earned to the msg.sender

### exit

```solidity
function exit() external
```

Exits someone

_This function lets the caller withdraw its staking and claim rewards_

### stakeOnBehalf

```solidity
function stakeOnBehalf(uint256 amount, address onBehalf) external
```

Allows to stake on behalf of another address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | Amount to stake |
| onBehalf | address | Address to stake onBehalf of |

### _stake

```solidity
function _stake(uint256 amount, address onBehalf) internal
```

Internal function to stake called by `stake` and `stakeOnBehalf`

_Before calling this function, it has already been verified whether this address was a zero address or not_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | Amount to stake |
| onBehalf | address | Address to stake on behalf of |

### notifyRewardAmount

```solidity
function notifyRewardAmount(uint256 reward) external
```

Adds rewards to be distributed

_This reward will be distributed during `rewardsDuration` set previously_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reward | uint256 | Amount of reward tokens to distribute |

### recoverERC20

```solidity
function recoverERC20(address tokenAddress, address to, uint256 amount) external
```

Withdraws ERC20 tokens that could accrue on this contract

_A use case would be to claim tokens if the staked tokens accumulate rewards_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tokenAddress | address | Address of the ERC20 token to withdraw |
| to | address | Address to transfer to |
| amount | uint256 | Amount to transfer |

### setNewRewardsDistribution

```solidity
function setNewRewardsDistribution(address _rewardsDistribution) external
```

Changes the rewards distributor associated to this contract

_This function was also added by Angle Core Team
A compatibility check of the reward token is already performed in the current `RewardsDistributor` implementation
which has right to call this function_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _rewardsDistribution | address | Address of the new rewards distributor contract |

