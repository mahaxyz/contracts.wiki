# Solidity API

## BalancesUIHelper

### MOCK_ETH_ADDRESS

```solidity
address MOCK_ETH_ADDRESS
```

### balanceOf

```solidity
function balanceOf(address user, address token) public view returns (uint256)
```

### batchBalanceOfCross

```solidity
function batchBalanceOfCross(address[] users, address[] tokens) external view returns (uint256[] balances)
```

### batchBalanceOfSingle

```solidity
function batchBalanceOfSingle(address[] users, address[] tokens) external view returns (uint256[] balances)
```

### batchDetailsOf

```solidity
function batchDetailsOf(address[] tokens, address[] chainlinkOracles) external view returns (string[] names, string[] symbols, uint8[] decimals, uint256[] totalSupplies, int256[] prices)
```

### batchAllowancesOf

```solidity
function batchAllowancesOf(address[] users, address[] targets, address[] tokens) external view returns (uint256[] allowances)
```

