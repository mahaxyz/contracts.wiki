# Solidity API

## DDLayerZeroHub

A direct deposit module that sends ZAI to an L2 chain

_Assumes that the destination on the L2 chain is a valid contract with proper controls._

### destinationL2

```solidity
bytes32 destinationL2
```

### oftAdapter

```solidity
contract IOFT oftAdapter
```

### bridged

```solidity
uint256 bridged
```

### dstEid

```solidity
uint32 dstEid
```

### ethRefundAddress

```solidity
address ethRefundAddress
```

### initialize

```solidity
function initialize(address _hub, address _zai, bytes32 _destinationL2, address _oftAdapter, uint32 _dstEid) external
```

### receive

```solidity
receive() external payable
```

### deposit

```solidity
function deposit(uint256 wad) external
```

Deposit assets (ZAI) in the external pool.

_If the external pool requires a different amount to be passed in, the
conversion should occur here as the Hub passes ZAI amounts.
msg.sender must be the hub._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| wad | uint256 |  |

### depositToBridge

```solidity
function depositToBridge(uint256 wad) external payable
```

### withdraw

```solidity
function withdraw(uint256 wad) external
```

Withdraw assets (ZAI) from the external pool.

_Any withdrawn amount will be held in the contract_

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| wad | uint256 |  |

### preDebtChange

```solidity
function preDebtChange() external
```

Some external pools require actions before debt changes

### postDebtChange

```solidity
function postDebtChange() external
```

Some external pools require actions after debt changes

### assetBalance

```solidity
function assetBalance() external view returns (uint256)
```

Balance of assets this pool "owns".

_This could be greater than the amount the pool can withdraw due to lack of liquidity._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### maxDeposit

```solidity
function maxDeposit() external pure returns (uint256)
```

Maximum number of assets the pool could deposit at present.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### maxWithdraw

```solidity
function maxWithdraw() external view returns (uint256)
```

Maximum number of assets the pool could withdraw at present.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | uint256 number of assets in ZAI |

### redeemable

```solidity
function redeemable() external view returns (address)
```

returns address of redeemable tokens (if any)

