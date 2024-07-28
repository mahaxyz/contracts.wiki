# Solidity API

## VotingPowerCombined

### lpStaking

```solidity
contract IOmnichainStaking lpStaking
```

### tokenStaking

```solidity
contract IOmnichainStaking tokenStaking
```

### voter

```solidity
contract IPoolVoter voter
```

### init

```solidity
function init(address _owner, address _tokenStaking, address _lpStaking, address _voter) external
```

### setAddresses

```solidity
function setAddresses(address _tokenStaking, address _lpStaking, address _voter) external
```

### getVotes

```solidity
function getVotes(address account) external view returns (uint256)
```

_Returns the current amount of votes that `account` has._

### totalVotes

```solidity
function totalVotes() external view returns (uint256)
```

### getPastVotes

```solidity
function getPastVotes(address account, uint256 timepoint) external view returns (uint256)
```

_Returns the amount of votes that `account` had at a specific moment in the past. If the `clock()` is
configured to use block numbers, this will return the value at the end of the corresponding block._

### reset

```solidity
function reset(address _who) external
```

### getPastTotalSupply

```solidity
function getPastTotalSupply(uint256 timepoint) external view returns (uint256)
```

_Returns the total supply of votes available at a specific moment in the past. If the `clock()` is
configured to use block numbers, this will return the value at the end of the corresponding block.

NOTE: This value is the sum of all available votes, which is not necessarily the sum of all delegated votes.
Votes that have not been delegated are still part of total supply, even though they would not participate in a
vote._

### delegates

```solidity
function delegates(address) external pure returns (address)
```

### delegate

```solidity
function delegate(address) external pure
```

### delegateBySig

```solidity
function delegateBySig(address, uint256, uint256, uint8, bytes32, bytes32) external pure
```

