# Solidity API

## MorphoFixedPriceOracleProxy

A contract that returns a fixed price for morpho;

### getPrice

```solidity
function getPrice() public view returns (uint256 price_)
```

### initialize

```solidity
function initialize(uint256 price_, uint8 decimals_) external
```

### getPriceFor

```solidity
function getPriceFor(uint256 amount) public view returns (uint256)
```

### price

```solidity
function price() external view returns (uint256 price_)
```

Returns the price of 1 asset of collateral token quoted in 1 asset of loan token, scaled by 1e36.

