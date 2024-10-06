# Solidity API

## IL1BridgeCollateralL0

### process

```solidity
function process() external
```

## L1RestakingSweeperCron

### usdc

```solidity
address usdc
```

### limit

```solidity
uint256 limit
```

### depositCollateralL0

```solidity
contract IL1BridgeCollateralL0 depositCollateralL0
```

### constructor

```solidity
constructor(address _usdc, uint256 _limit, address _depositCollateralL0, address _governance) public
```

### setSweepLimit

```solidity
function setSweepLimit(uint256 _limit) public
```

### usdcToSweep

```solidity
function usdcToSweep() public view returns (uint256)
```

### shouldExecute

```solidity
function shouldExecute() public view returns (bool)
```

