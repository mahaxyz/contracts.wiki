# Solidity API

## PoolVoter

### staking

```solidity
contract IVotes staking
```

### reward

```solidity
contract IERC20 reward
```

### totalWeight

```solidity
uint256 totalWeight
```

### _pools

```solidity
address[] _pools
```

### gauges

```solidity
mapping(address => address) gauges
```

### isPool

```solidity
mapping(address => bool) isPool
```

### poolForGauge

```solidity
mapping(address => address) poolForGauge
```

### bribes

```solidity
mapping(address => address) bribes
```

### weights

```solidity
mapping(address => uint256) weights
```

### votes

```solidity
mapping(address => mapping(address => uint256)) votes
```

### poolVote

```solidity
mapping(address => address[]) poolVote
```

### usedWeights

```solidity
mapping(address => uint256) usedWeights
```

### index

```solidity
uint256 index
```

### supplyIndex

```solidity
mapping(address => uint256) supplyIndex
```

### claimable

```solidity
mapping(address => uint256) claimable
```

### init

```solidity
function init(address _staking, address _reward) external
```

Initializes the PoolVoter contract with the specified staking and reward tokens.

_This function is called only once during deployment._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _staking | address | The address of the staking token (VE token). |
| _reward | address | The address of the reward token. |

### setStaking

```solidity
function setStaking(address _staking) external
```

Sets the staking token address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _staking | address | The new staking token address |

### setRewardToken

```solidity
function setRewardToken(address _reward) external
```

Sets the reward token address

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _reward | address | The new reward token address |

### reset

```solidity
function reset(address _who) external
```

Resets the user's voting state, clearing their previous votes and weights.

_Only callable by the owner of the contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _who | address | the user who's voting state is reset |

### vote

```solidity
function vote(address[] _poolVote, uint256[] _weights) external
```

Allows a user to vote for multiple pools with corresponding weights.

_The number of elements in _poolVote and _weights arrays must be the same._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _poolVote | address[] | An array of pool addresses the user is voting for. |
| _weights | uint256[] | An array of weights corresponding to each pool vote. |

### registerGauge

```solidity
function registerGauge(address _asset, address _gauge, address _bribe) external returns (address)
```

Registers a new gauge for a pool, linking the pool to its gauge contract.

_Only callable by the owner of the contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _asset | address | The address of the pool asset. |
| _gauge | address | The address of the gauge contract for the specified pool. |
| _bribe | address | The address of the bribe contract for the specified pool. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | address | The address of the registered gauge contract. |

### updateFor

```solidity
function updateFor(address _gauge) external
```

Updates the distribution state for a specific gauge, accruing rewards based on supplied tokens.

_This function is internal and automatically called during certain operations._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _gauge | address | The address of the gauge contract to update. |

### distribute

```solidity
function distribute() external
```

Distributes rewards to all registered gauge contracts.

_This function distributes rewards to gauge contracts for all pools from index 0 to the total number of pools._

### distribute

```solidity
function distribute(address[] _gauges) external
```

Distributes rewards to specified gauge contracts.

_This function iterates through the provided array of gauge contracts and distributes rewards to each one._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _gauges | address[] | An array of gauge contract addresses to distribute rewards to. |

### pools

```solidity
function pools() external view returns (address[])
```

Gets the array of all pool addresses registered in the contract.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | address[] | An array containing all registered pool addresses. |

### length

```solidity
function length() external view returns (uint256)
```

Gets the total number of registered pools in the contract.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The total count of registered pools. |

### getPoolWeights

```solidity
function getPoolWeights() external view returns (uint256[])
```

_Returns the weights associated with a specific pool._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256[] | The weights of the specified pool. |

### getUserVotes

```solidity
function getUserVotes(address user) external view returns (uint256[])
```

_Returns an array of votes corresponding to a user across all pools._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| user | address | The address of the user for which votes are queried. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256[] | An array containing the votes of the specified user for each pool. |

### poke

```solidity
function poke(address who) external
```

Updates a user's voting state based on their current staking balance and previous votes.

_This function is public and can be called by anyone._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| who | address | The address of the user whose voting state is being updated. |

### distribute

```solidity
function distribute(address _gauge) public
```

Distributes rewards to a gauge contract, allowing users to claim their earned rewards.

_This function is reentrant and can be called multiple times._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _gauge | address | The address of the gauge contract to distribute rewards to. |

### notifyRewardAmount

```solidity
function notifyRewardAmount(uint256 amount) external
```

Notifies the contract of a reward amount, allowing it to distribute rewards to users.

_This function is reentrant and can be called multiple times._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The amount of rewards being notified to the contract. |

### distribute

```solidity
function distribute(uint256 start, uint256 finish) public
```

Distributes rewards to gauge contracts for a specified range of pools.

_This function iterates through the pools from the starting index (inclusive) to the ending index (exclusive),
     distributing rewards to the corresponding gauge contracts._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| start | uint256 | The starting index of the pools to distribute rewards to. |
| finish | uint256 | The ending index of the pools to distribute rewards to (exclusive). |

### _reset

```solidity
function _reset(address _who) internal
```

Internal function to reset a user's voting state, clearing their votes and weights.

_This function is used internally and not meant to be directly called outside the contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _who | address | The address of the user whose state is being reset. |

### _vote

```solidity
function _vote(address _who, address[] _poolVote, uint256[] _weights) internal
```

Internal function for processing a user's vote for multiple pools with weights.

_This function is used internally and not meant to be directly called outside the contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _who | address | The address of the user who is voting. |
| _poolVote | address[] | An array of pool addresses the user is voting for. |
| _weights | uint256[] | An array of weights corresponding to each pool vote. |

### _updateFor

```solidity
function _updateFor(address _gauge) internal
```

Internal function to update the distribution state for a gauge contract.

_This function is used internally and not meant to be directly called outside the contract._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _gauge | address | The address of the gauge contract to update. |

### getRevision

```solidity
function getRevision() internal pure virtual returns (uint256)
```

Gets the revision number of the contract implementation.

_This function is internal and is used for contract versioning._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The revision number of the contract. |

