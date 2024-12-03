# Solidity API

## L1BridgeCollateralL0

Credits any collateral bridged from various L2s via layerzero into the adapter for accounting purposes.

### EXECUTOR_ROLE

```solidity
bytes32 EXECUTOR_ROLE
```

### adapter

```solidity
address adapter
```

The layerzero OFT adapter on mainnet

### stablecoin

```solidity
contract IERC20 stablecoin
```

The stablecoin address on mainnet

### psm

```solidity
contract IPegStabilityModule psm
```

The RestakeManager contract - deposits into the protocol are restaked here

### collateral

```solidity
contract IERC20 collateral
```

The collateral token address - will be sent via bridge from L2

### odos

```solidity
address odos
```

The odos contract address

### constructor

```solidity
constructor(contract IPegStabilityModule _psm, address _adapter, address _odos) public
```

### process

```solidity
function process() public
```

### processWithOdos

```solidity
function processWithOdos(contract IERC20 token, bytes data) public
```

### recall

```solidity
function recall(address _token) external
```

