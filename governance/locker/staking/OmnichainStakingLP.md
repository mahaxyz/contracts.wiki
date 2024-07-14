# Solidity API

## OmnichainStakingLP

### oracleLP

```solidity
contract ILPOracle oracleLP
```

### oracleZERO

```solidity
contract IAggregatorV3Interface oracleZERO
```

### init

```solidity
function init(address _locker, address _zeroToken, address _poolVoter, uint256 _rewardsDuration, address _lpOracle, address _zeroPythAggregator, address _owner, address _distributor) external
```

### receive

```solidity
receive() external payable
```

### _getTokenPower

```solidity
function _getTokenPower(uint256 amount) internal view returns (uint256 power)
```

Calculate voting power based on how much the LP token is worth in ZERO terms

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The LP token amount |

