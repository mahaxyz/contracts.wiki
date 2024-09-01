# Solidity API

## AerodromeLPOracle

A contract that returns a price of an LP token on Aerdrome.

_Reference from
https://github.com/AlphaFinanceLab/alpha-homora-v2-contract/blob/master/contracts/oracle/UniswapV2Oracle.sol_

### pool

```solidity
contract IAerodromePool pool
```

### tokenAPriceFeed

```solidity
contract IAggregatorV3Interface tokenAPriceFeed
```

### tokenBPriceFeed

```solidity
contract IAggregatorV3Interface tokenBPriceFeed
```

### stable

```solidity
bool stable
```

### decimals0

```solidity
uint256 decimals0
```

### decimals1

```solidity
uint256 decimals1
```

### constructor

```solidity
constructor(address _tokenAPriceFeed, address _tokenBPriceFeed, address _pool) public
```

### getPriceFor

```solidity
function getPriceFor(uint256 amount) public view returns (int256)
```

### getPrice

```solidity
function getPrice() public pure returns (int256 price)
```

Gets the price of the liquidity pool token.

_This function fetches reserves from the Nile AMM and uses a pre-defined price for tokens to calculate the LP
token price._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| price | int256 | The price of the liquidity pool token. |

