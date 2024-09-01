# Solidity API

## DumbAggregatorOracle

### decimals_

```solidity
uint8 decimals_
```

### description_

```solidity
string description_
```

### constructor

```solidity
constructor(uint8 _decimals, string _description) internal
```

### getAnswer

```solidity
function getAnswer(uint256) public view returns (int256)
```

### decimals

```solidity
function decimals() public view returns (uint8)
```

### description

```solidity
function description() public view returns (string)
```

### getTimestamp

```solidity
function getTimestamp(uint256) public view returns (uint256)
```

### latestAnswer

```solidity
function latestAnswer() public view returns (int256)
```

### getPrice

```solidity
function getPrice() public view virtual returns (int256 price)
```

### latestTimestamp

```solidity
function latestTimestamp() public view returns (uint256)
```

### version

```solidity
function version() public pure returns (uint256)
```

### getRoundData

```solidity
function getRoundData(uint80) public view returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound)
```

### latestRoundData

```solidity
function latestRoundData() public view returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound)
```

