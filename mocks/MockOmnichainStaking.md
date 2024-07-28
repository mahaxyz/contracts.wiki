# Solidity API

## MockOmnichainStaking

### init

```solidity
function init() external
```

### initWithData

```solidity
function initWithData(address _locker, address _weth, address _rewardToken1, uint256 _rewardsDuration, address _distributor) external
```

### mint

```solidity
function mint(address _to, uint256 _amount) external
```

### burn

```solidity
function burn(address _to, uint256 _amount) external
```

### underlying

```solidity
function underlying() external view returns (address)
```

### _getTokenPower

```solidity
function _getTokenPower(uint256 amount) internal pure returns (uint256 power)
```

