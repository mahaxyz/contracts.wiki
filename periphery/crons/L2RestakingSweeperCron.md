# Solidity API

## L2RestakingSweeperCron

### gelatoooooo

```solidity
address gelatoooooo
```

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
contract IL2DepositCollateralL0 depositCollateralL0
```

### initialize

```solidity
function initialize(address _gelatoooooo, address _usdc, uint256 _limit, address _depositCollateralL0, address _governance) public
```

### receive

```solidity
receive() external payable
```

### setSweepLimit

```solidity
function setSweepLimit(uint256 _limit) public
```

### setGelatoooooo

```solidity
function setGelatoooooo(address _gelatoooooo) public
```

### usdcToSweep

```solidity
function usdcToSweep() public view returns (uint256)
```

### feeEthToTransfer

```solidity
function feeEthToTransfer() public view returns (uint256)
```

### shouldExecute

```solidity
function shouldExecute() public view returns (bool)
```

### execute

```solidity
function execute() public payable
```

### refundETH

```solidity
function refundETH() public
```

