# Solidity API

## L1BridgeCollateralL0

Credits any collateral bridged from various L2s via layerzero into the adapter for accounting purposes.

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

### constructor

```solidity
constructor(contract IPegStabilityModule _psm, address _adapter, address _endpoint) public
```

### _lzReceive

```solidity
function _lzReceive(struct Origin, bytes32, bytes, address, bytes) internal virtual
```

_Internal function to handle the receive on the LayerZero endpoint.
_executor The address of the executor.
_extraData Additional data._

### process

```solidity
function process() public
```

### recall

```solidity
function recall(address _token) external
```

