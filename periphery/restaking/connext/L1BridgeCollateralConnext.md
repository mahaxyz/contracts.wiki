# Solidity API

## L1BridgeCollateralConnext

### xZAI

```solidity
contract IERC20 xZAI
```

The xZAI token address

### zai

```solidity
contract IERC20 zai
```

The zai token address

### psm

```solidity
contract IPegStabilityModule psm
```

The RestakeManager contract - deposits into the protocol are restaked here

### collateral

```solidity
contract IERC20 collateral
```

The wETH token address - will be sent via bridge from L2

### lockbox

```solidity
contract IXERC20Lockbox lockbox
```

The lockbox contract for ZAI - minted ZAI is sent here

### connext

```solidity
address connext
```

The address of the main Connext contract

### initialize

```solidity
function initialize(contract IERC20 _zai, contract IERC20 _xZai, contract IPegStabilityModule _psm, contract IERC20 _collateral, contract IXERC20Lockbox _lockbox, address _connext) public
```

_Initializes the contract with initial vars_

### xReceive

```solidity
function xReceive(bytes32 _transferId, uint256 _amount, address _asset, address _originSender, uint32 _origin, bytes) external returns (bytes)
```

Accepts collateral from the bridge

_This function will take all collateral and deposit it into maha
         The ZAI from the deposit will be sent to the lockbox to be wrapped into xZAI
         The xZAI will be burned so that the xZAI on the L2 can be unwrapped for ZAI later_

