# Solidity API

## IPool

### supply

```solidity
function supply(address asset, uint256 amount, address onBehalfOf, uint16 referralCode) external
```

### withdraw

```solidity
function withdraw(address asset, uint256 amount, address to) external
```

## DDZeroLendV1

A direct deposit module that deposits into ZeroLend directly

### pool

```solidity
contract IPool pool
```

### z0USDz

```solidity
contract IERC20 z0USDz
```

### initialize

```solidity
function initialize(address _hub, address _zai, address _pool, address _z0USDz) external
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

### withdraw

```solidity
function withdraw(uint256 wad) external
```

Withdraw assets (ZAI) from the external pool.

_If the external pool requires a different amount to be passed in
the conversion should occur here as the Hub passes ZAI amounts.
msg.sender must be the hub._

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
function assetBalance() public view returns (uint256)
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

### _min

```solidity
function _min(uint256 x, uint256 y) internal pure returns (uint256 z)
```

