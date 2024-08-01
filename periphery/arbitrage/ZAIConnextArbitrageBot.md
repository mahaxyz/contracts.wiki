# Solidity API

## ZAIConnextArbitrageBot

A permission-less arbitrage bot will execute an arbitrage trade cross-chain using Connext

### zai

```solidity
contract IStablecoin zai
```

### psm

```solidity
contract IPegStabilityModule psm
```

### constructor

```solidity
constructor(address _zai, address _psm) public
```

### arbitrage

```solidity
function arbitrage() external
```

Executes an arbitrage trade to mint or burn ZAI stablecoin

### _buy

```solidity
function _buy(uint256 amount) internal
```

### _sell

```solidity
function _sell(uint256 amount) internal
```

