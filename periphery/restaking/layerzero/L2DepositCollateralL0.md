# Solidity API

## L2DepositCollateralL0

Allows L2 minting of zai tokens in exchange for deposited assets

_Tokens are sent to this contract via deposit, zai is minted for the user,
         and funds are batched and bridged down to the L1 for depositing into the maha protocol._

### rate

```solidity
uint256 rate
```

The rate at which the deposit token is converted to OFT

### slippage

```solidity
uint256 slippage
```

The slippage allowed for the bridge

### MAX_SLIPPAGE

```solidity
uint256 MAX_SLIPPAGE
```

The maximum slippage allowed for the bridge

### oft

```solidity
contract IStablecoinOFT oft
```

The OFT token address

### depositToken

```solidity
contract IERC20 depositToken
```

The deposit token address - this is what users will deposit to mint the OFT

### stargate

```solidity
contract IStargate stargate
```

The address of the stargate bridge

### bridgeTargetAddress

```solidity
bytes32 bridgeTargetAddress
```

The contract address where the bridge call should be sent on mainnet ETH

### allowedBridgeSweepers

```solidity
mapping(address => bool) allowedBridgeSweepers
```

The mapping of allowed addresses that can trigger the bridge function

### Deposit

```solidity
event Deposit(address from, uint256 amountIn, uint256 amountOut)
```

### BridgeSwept

```solidity
event BridgeSwept(bytes32 bridgeTargetAddress, address caller, uint256 balance)
```

### initialize

```solidity
function initialize(contract IStablecoinOFT _oft, contract IERC20 _depositToken, contract IStargate _stargate, bytes32 _bridgeTargetAddress, address _governance, uint256 _rate, uint256 _slippage) public
```

### deposit

```solidity
function deposit(uint256 _amountIn) external returns (uint256 amountOut)
```

### sweep

```solidity
function sweep(uint256 amount) public payable
```

### setAllowedBridgeSweeper

```solidity
function setAllowedBridgeSweeper(address _sweeper, bool _allowed) external
```

### setStargatePool

```solidity
function setStargatePool(address _stargate) external
```

### recoverERC20

```solidity
function recoverERC20(address _token, uint256 _amount, address _to) external
```

### setRate

```solidity
function setRate(uint256 _rate) external
```

