# Solidity API

## MorphoFixedPriceOracle

A contract that returns a fixed price

### constructor

```solidity
constructor(int256 _price, uint8 _decimals) public
```

### getPrice

```solidity
function getPrice() public view returns (int256 _price)
```

### initialize

```solidity
function initialize(int256 _price, uint8 _decimals) external
```

### getPriceFor

```solidity
function getPriceFor(uint256 amount) public view returns (int256)
```

### price

```solidity
function price() external view returns (uint256 _price)
```

Returns the price of 1 asset of collateral token quoted in 1 asset of loan token, scaled by 1e36.

