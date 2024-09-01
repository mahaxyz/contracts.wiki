# Solidity API

## FixedPriceOracle

A contract that returns a fixed price

### constructor

```solidity
constructor(int256 _price, uint8 _decimals) public
```

### getPrice

```solidity
function getPrice() public view returns (int256 price)
```

### getPriceFor

```solidity
function getPriceFor(uint256 amount) public view returns (int256)
```

