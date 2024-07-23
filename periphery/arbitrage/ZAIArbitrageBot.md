# Solidity API

## ZAIArbitrageBot

A permission-less arbitrage bot that can mint and burn ZAI stablecoin and maintain the peg using the PSM
module

_This uses the odos router to swap tokens_

### zai

```solidity
contract IZaiStablecoin zai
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

