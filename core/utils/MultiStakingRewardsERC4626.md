# Solidity API

## MultiStakingRewardsERC4626

The `MultiStakingRewardsERC4626` contracts allows to stake an ERC20 token and receieve multiple other ERC20
rewards

_This contracts is designed to be used via a proxy and follows the ERC4626 standard.
This contracts needs at least two reward tokens to be used_

### DISTRIBUTOR_ROLE

```solidity
bytes32 DISTRIBUTOR_ROLE
```

### periodFinish

```solidity
mapping(contract IERC20 => uint256) periodFinish
```

Time at which distribution ends

### rewardRate

```solidity
mapping(contract IERC20 => uint256) rewardRate
```

Reward per second given to the staking contract, split among the staked tokens

### rewardsDuration

```solidity
uint256 rewardsDuration
```

Duration of the reward distribution

### lastUpdateTime

```solidity
mapping(contract IERC20 => uint256) lastUpdateTime
```

Last time `rewardPerTokenStored` was updated

### rewardPerTokenStored

```solidity
mapping(contract IERC20 => uint256) rewardPerTokenStored
```

Helps to compute the amount earned by someone
Cumulates rewards accumulated for one token since the beginning.
Stored as a uint so it is actually a float times the base of the reward token

### userRewardPerTokenPaid

```solidity
mapping(contract IERC20 => mapping(address => uint256)) userRewardPerTokenPaid
```

Stores for each account the `rewardPerToken`: we do the difference
between the current and the old value to compute what has been earned by an account

### rewards

```solidity
mapping(contract IERC20 => mapping(address => uint256)) rewards
```

Stores for each account the accumulated rewards

### rewardToken1

```solidity
contract IERC20 rewardToken1
```

### rewardToken2

```solidity
contract IERC20 rewardToken2
```

### __MultiStakingRewardsERC4626_init

```solidity
function __MultiStakingRewardsERC4626_init(string name, string symbol, address _stakingToken, address _governance, address _rewardToken1, address _rewardToken2, uint256 _rewardsDuration) internal
```

Initializes the staking contract with a first set of parameters

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string |  |
| symbol | string |  |
| _stakingToken | address |  |
| _governance | address |  |
| _rewardToken1 | address | First ERC20 token given as reward |
| _rewardToken2 | address | Second ERC20 token given as reward |
| _rewardsDuration | uint256 | Duration of the staking contract |

### lastTimeRewardApplicable

```solidity
function lastTimeRewardApplicable(contract IERC20 token) public view returns (uint256)
```

Queries the last timestamp at which a reward was distributed

_Returns the current timestamp if a reward is being distributed and the end of the staking
period if staking is done_

### rewardPerToken

```solidity
function rewardPerToken(contract IERC20 token) public view returns (uint256)
```

Used to actualize the `rewardPerTokenStored`

_It adds to the reward per token: the time elapsed since the `rewardPerTokenStored` was
last updated multiplied by the `rewardRate` divided by the number of tokens_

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
| token | contract IERC20 |  |
| account | address | Address for which the request is made |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | How much a given account earned rewards |

### approveUnderlyingWithPermit

```solidity
function approveUnderlyingWithPermit(uint256 value, uint256 deadline, uint8 v, bytes32 r, bytes32 s) external
```

### _withdraw

```solidity
function _withdraw(address caller, address receiver, address owner, uint256 assets, uint256 shares) internal virtual
```

_Withdraw/redeem common workflow._

### _deposit

```solidity
function _deposit(address caller, address receiver, uint256 assets, uint256 shares) internal virtual
```

_Deposit/mint common workflow._

### _updateReward

```solidity
function _updateReward(contract IERC20 token, address account) internal
```

Called frequently to update the staking parameters associated to an address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 |  |
| account | address | Address of the account to update |

### getReward

```solidity
function getReward(address who, contract IERC20 token) public
```

Triggers a payment of the reward earned to the msg.sender

### notifyRewardAmount

```solidity
function notifyRewardAmount(contract IERC20 token, uint256 reward) external
```

Adds rewards to be distributed

_This reward will be distributed during `rewardsDuration` set previously_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | contract IERC20 |  |
| reward | uint256 | Amount of reward tokens to distribute |

